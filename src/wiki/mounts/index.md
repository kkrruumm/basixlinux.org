title: Basix Wiki

# Introduction

I've long been slightly annoyed by fstab and crypttab both, largely syntactically.

crypttab in particular, though, seems to not have a "standard" way to parse/handle it, and I deemed an awk (or otherwise) parser for it to be a bit of a nonsensical solution when `cryptsetup` commands are literally right there.

Thus, [stab](https://github.com/kkrruumm/stab) was created. This is an *extremely* small POSIX shell script that exists to unlock LUKS devices and mount filesystems.

A standard Basix system does not have an /etc/fstab nor a /etc/crypttab, though you may add these if you want! (fstab will still be handled normally if the user creates it, stab *is* optional, no pressure!)

# Usage

Most questions should be covered by the readme on the [stab repo](https://github.com/kkrruumm/stab).

However, reiterating most of it here:

## Filesystem structure

`stab` looks for "mountfiles" in, by default, `/etc/mnt.d`.

These "mountfiles" are just POSIX shell scripts that are sourced (executed) to set variables.

Given these files are run as root, stab will refuse to run files that aren't writable only to root (this would be super insecure otherwise).

An example of this directory structure may be:

```
/etc/mnt.d
├── 05-proc
├── 10-tmp
├── 20-esp
├── 20-esp.new
└── 30-zram
```

...where they are run in the order they come in. Note the 10/20/30 at the start of the filenames.

## Options

Every option here is optional, anything unset by a file is empty, and values are never inherited from the environment:

* `dev` - what to mount, a path like `/dev/sda2`, `UUID=`, `LABEL=`, `PARTUUID=`, `PARTLABEL=`, or a source like `tmpfs`, `proc`, `or host:/export`
* `dir` - where to mount it, created if it doesn't exist. if this isn't specified, nothing will be mounted.
* `type` - filesystem type passed to `mount`, leave it out to let `mount` detect it. `swap` means run `swapon` instead of mounting something.
* `opts` - mount options passed to `mount`, e.g. `noatime,nodev`
* `fsck` - set to run `fsck -p` prior to mounting, if it reports errors it couldnt fix, the device will not be mounted.
* `luks` - LUKS device to unlock first, same formats as `dev`
* `luks_name` - name for the unlocked device under `/dev/mapper`, defaults to the mountfile name
* `luks_key` - keyfile, without it `cryptsetup` will prompt for the passphrase
* `luks_header` - detached LUKS header file
* `luks_discard` - set to allow TRIM, off by default due to privacy concerns
* `swap_pri` - swap priority passed to `swapon`, only used with `type=swap`

## Examples

tmpfs (shipped by default as `/etc/mnt.d/10-tmp`):

```
dev=tmpfs
dir=/tmp
type=tmpfs
opts=defaults,nosuid,nodev
```

An encrypted filesystem unlocked with a key with TRIM enabled:

```
luks=UUID=1234abcd-...
luks_key=/root/home.key
luks_discard=1
dir=/home
type=xfs
```

Note that I do **NOT** recommend enabling TRIM on LUKS partitions. This is for the sake of demonstration.

A bind mount:

```
dev=/data/www
dir=/srv/www
opts=bind
```

Now, for a bit of a complex example, 8G of zram with lz4 compression and a swap priority of 100:

```
z=/sys/block/zram0
[ -e "$z" ] || modprobe zram || return 1
[ "$(cat "${z}/disksize")" = 0 ] && {
    printf '%s\n' 'lz4' > "${z}/comp_algorithm" 2>/dev/null
    printf '%s\n' '8G' > "${z}/disksize" || return 1
    mkswap /dev/zram0 >/dev/null || return 1
}
dev=/dev/zram0
type=swap
swap_pri=100
```

As you can see, since these are just POSIX shell scripts, we can "abuse" that a little bit.

# Notes

The root filesystem isn't and shouldn't be handled by this, your initramfs or init system or kernel or whatever else should mount it instead.

`UUID=/LABEL=` lookups use `findfs` or `blkid` (util-linux, busybox, or toybox), `PARTUUID=` and `PARTLABEL=` need `util-linux` which is not installed by default.

Mounts with spaces in their path aren't recognized as already mounted, a second run will attempt to mount them again. This is completely harmless, though is reported as a failure.

Swap isn't checked first, a second run will just error.

Nothing is unmounted or locked at shutdown (the init takes the role of maiden).

If you're one for picking about how things work (I'd sure hope so), `stab` is, by default, run by `/usr/lib/nitro/scripts/stab` as part of SYS.
