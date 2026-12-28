title: Basix Wiki

While generally unmodified, `musl` on Basix has been "hooked" to apply the kernel's [Landlock API](https://docs.kernel.org/userspace-api/landlock.html) to any binary on the system.

This is a bit of a hack, and has been done by simply adding a function call to the start of `execve()` on Basix musl builds. With that said, this seems to me to be quite effective for providing sandboxing without "solutions" like containers.

Most packages that have a reason to be sandboxed already have profiles shipped with them as part of their packages, toggled by the global `landlock` use flag.

This may be considered a "replacement" for traditional [MAC](https://en.wikipedia.org/wiki/Mandatory_access_control) solutions such as SELinux and Apparmor.

Yes, there is a *tiny* performance penalty because of this.

# Usage

If you navigate to `/etc/landlock.d` on a Basix system that has the `landlock` use flag globally enabled, you will see a bunch of files. These files, when named after a binary on the system, will apply the Landlock API to the binary that is named the same way. Any restrictions imposed via one of these files will additionally be inherited by any children of the parent process, as well as their children and so on.

For example,

```
(0) sagittarius landlock.d > ls
Xwayland           curl               gpg                lz4cat             rec                sfeed_opml_import  tail               wl-copy
adb                cut                gpgsm              metaflac           remote-viewer      sfeed_plain        tar                xmllint
b3sum              dhcpcd             gpgv               mldsa-cli          rtorrent           sfeed_twtxt        tr                 xsltproc
brogue-bin         diff               grim               mpv                s6-log             sfeed_web          uniq               yt-dlp
brotli             djpeg              head               ncdu               seatd              sfeed_xmlenc       unlz4              zstd
bsdtar             du                 imv                nm                 senpai             shellcheck         unzip              zstdcat
bsdunzip           exiftool           imv-wayland        ntpd               sfeed              slurp              unzstd             zstdmt
cataclysm          fastboot           jpegtran           objdump            sfeed_atom         sox                virt-viewer
cataclysm-tiles    ffmpeg             jq                 od                 sfeed_frames       soxi               virtlogd
chafa              ffprobe            lowdown            pipemixer          sfeed_gopher       stat               wc
cjpeg              file               ls                 play               sfeed_html         strings            wget
cloc               flac               lz4                profanity          sfeed_json         swaybg             whois
cmus               fnott              lz4c               readelf            sfeed_mbox         swayimg            wiremix
(0) sagittarius landlock.d > 
```

Since one of my primary goals here was simple and readable configuration, there are very few "keywords" possible in such a "profile."

In particular, the following keywords are available:

* ``rw <path>`` - Where the binary can read and write to
* ``ro <path>`` - Where the binary can only read
* ``rx <path>`` - Where the binary can execute things
* ``unix <path>`` - Where the binary can connect to sockets
* ``argv {ro,rw}`` - Read/write for paths passed to the binary via `argv`
* ``nonet`` - When set, the binary will not be able to network.
* ``scoped`` - When set, the binary will not be able to send signals or abstract sockets to anything outside.

When specifying paths, ``~`` and ``.`` will "expand" as expected.

When a file for a binary exists here, anything not specifically allowed by such a profile will be denied.

If an executable does not have an associated policy, it will be allowed to run as normal.

## Foreign

Statically linked binaries from another musl, golang binaries, as well as things a user may just download and run from their home directory are, of course, problematic.

Any executable that isn't owned by the root user will immediately fall through to a "foreign" policy, which is not enabled by default.

If you wish to globally handle "foreign executables," you may create a special policy file at `/etc/landlock.d/.foreign`, which will apply to anything the system considers "untrustworthy," in that it isn't owned by root or is writable to users who are not root.

## Examples

The default `yt-dlp` profile as shipped by its package, assuming its `landlock` use flag is enabled:

```
(0) sagittarius landlock.d > cat yt-dlp
# yt-dlp
# saves to pwd, ~/Videos, or any existing dir given with -P
# yt-dlp starts ffmpeg to put things together so ffmpegs policy has to allow the same places
#
# keep in mind starting this from ~ means it can write to all of ~, and this is a particular
# case because given a js engine you're quite literally running google js on your system as
# your user, which is questionable at best

rw .
rw ~/Videos

# -P and files like those given to --cookies or -a
argv rw

# config, plugins
ro ~/.config/yt-dlp
ro ~/.netrc

# it cant create this itself so mkdir -p ~/.cache/yt-dlp, without it everything will work
# but some sits may be slower
rw ~/.cache/yt-dlp

# --cookies-from-browser needs the profile of your browser here, which includes all of
# your logins so only add it if you really actually genuinely think you need that

# certificates and dns
ro /etc

ro /dev/urandom
rw /tmp
rw /dev/null
rw /dev/tty
scoped
(0) sagittarius landlock.d >
```

## Logging

Make sure you've enabled the `audit=1` kernel parameter.

In addition to the `landlock` use flag, the `musl` package has a `landlock_log` use flag which is enabled by default.

When enabled, a service that will read out anything the kernel rejects will be created. Assuming the existence of a `LOG@` service such as the one that exists by default, when this landlock service is enabled, a log of rejections will be kept in `/var/log/landlock`, the same as logs from any other service.

This is quite valuable as it enables an administrator to see what executables have attempted to do that their policy does not allow. This is useful for both creating a policy for an application, as well as monitoring executables that are misbehaving.

For example, if `touch` attempts to write in `/etc/landlock.d` but has not been allowed to, a log may consist of:

```
2026-12-27 22:58:59.729385501  audit: type=1423 audit(1798433939.727:67): domain=1652741b9 blockers=fs.make_reg path="/etc/landlock.d" dev="dm-0" ino=1074695312
2026-12-27 22:58:59.729419290  audit: type=1424 audit(1798433939.727:67): domain=1652741b9 status=allocated mode=enforcing pid=2467 uid=0 exe="/usr/bin/busybox" comm="touch"
2026-12-27 22:58:59.750446541  audit: type=1424 audit(1798433939.747:68): domain=1652741b9 status=deallocated denials=1
```

## Policy generation

When the `landlock` use flag is enabled on the `musl` package, a small shell/awk script to generate policy lines that would have allowed the rejected action will be available as `landlock-suggest`.

For example, if a policy exists that doesn't allow `touch` to write in `/etc/landlock.d`, once this disallowed action takes place, a policy action that would have allowed it can be generated from the logs described above:

```
/etc/landlock.d # touch hi
touch: hi: Permission denied
/etc/landlock.d # landlock-suggest touch
touch: rw /etc/landlock.d   # fs.make_reg
/etc/landlock.d #
```

Do treat what this script generates with care and do not blindly add things to your policies.

# Notes

This is not a silver bullet and should not be treated as such.

This is one of those random ideas I had at 3AM and chose to experiment with that seems to have worked out well enough to justify including it. Treat it as such, and probably don't rely only on this for sandboxing.

This was inspired by OpenBSD's `pledge` and `unveil`, but they have several things we unfortunately do not. In an ideal world, Linux would have a way to record the libc's memory address range so that syscalls can be restricted to specifically that range. Unfortunately, as of right now, this does not seem possible.

Binaries here are not responsible for restricting themselves, that would defeat at least a little bit of the point.

Not **everything** warrants sandboxing, but in general anything that handles untrusted data (web browsers for example) should be.

The source code for this is [here](https://github.com/kkrruumm/basix-packages/blob/main/sys/musl/files/landlock_exec.c).
