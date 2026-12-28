title: Basix Wiki

# Kernel Parameters

Given the DIY nature of the Basix, I do not set kernel parameters by default in the kernel configuration.

However, there are a multitude of these you may wish to apply. A very brief few:

* `lockdown=confidentiality` - Attempts to separate userland and the kernel more. Userspace, including root, cannot modify the running kernel. When set to confidentiality as opposed to `integrity`, userspace also cannot *read* kernel memory nor extract kernel secrets.

* `module.sig_enforce=1` - Force all loaded kernel modules to be signed. This will likely break out-of-tree modules, so you may have to sign those yourself. During a kernel compile on Basix, all in-tree modules are signed automatically, so most people may just enable this.

* `page_alloc.shuffle=1` - Enables the kernel's page allocator shuffling feature. This randomizes the order of free pages in the buddy allocators free lists. Without this, the kernel will give out physical memory in a predictable/ascending order.

* `randomize_kstack_offset=1` - Enables the kernel's per-syscall kernel stack offset randomization. On every syscall entry, the kernel shifts where this syscall's stack frame begins by a random amount, so the layout of the kernel stack becomes more random.

* `init_on_free=1` - Explicitly zeroes memory that is freed. This one comes with a performance penalty, but is enabled on Basix kernels by default. This feature largely exists to prevent things like [cold boot attacks](https://en.wikipedia.org/wiki/Cold_boot_attack).

..and just, like, so many more things. You should do some reading around on [kernel.org](https://docs.kernel.org/admin-guide/kernel-parameters.html) for more information.

# sysctl

Basix ships a default sysctl configuration at `/etc/sysctl.d/10-basix.conf` with some moderately aggressive hardening options. This file may be edited by the user, but preferably one will "shadow" it with `/etc/sysctl.conf` or a config in `sysctl.d` that will be read out later, such as `/etc/sysctl.d/99-myconfig.conf`.

You may view this file and its many comments either on your filesystem, or [here](https://github.com/kkrruumm/basix-packages/blob/main/baselayout/files/sysctl.d/10-basix.conf).

You should read up on the possible sysctl options [here](https://docs.kernel.org/admin-guide/sysctl/index.html).

# Restricting /proc access

By default on most Linux distributions (including Basix), all users have full read access to /proc and can view things running as other users.

You may wish to create a group that permits access to this for users that may need it, such as your own. Assuming you do, this makes recon a bit more annoying.

To set this up, you may, assuming busybox:

``addgroup -S proc`` to create a `proc` group

Then, ``/proc`` must be remounted to enforce this. Assuming usage of the `stab` filesystem mount script (take a look at the [stab page]()), a user may:

`/etc/mnt.d/05-proc`:
```
mount -o remount,rw,nosuid,nodev,noexec,relatime,hidepid=2,gid=proc /proc || return
```

...to remount `/proc` with read only permissions for members of `proc`.

`hidepid=2` in this context is "invisible." What this means is that users that aren't a member of `proc` cannot see other users' processes *at all* and is what I recommend.

If this were instead set to 1, other users' `/proc/<pid>/` directories would still be listed, but non-members would be unable to look inside of them.

You should then add your user to the `proc` group if you want your user to be able to see all running processes, for example, assuming busybox:

```
addgroup kris proc
```

...where `kris` is your own username.

There is a chance that this breaks some things, GNOME's `gdm` comes to mind, but that isn't packaged anyway (and probably won't be).
