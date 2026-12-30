title: Basix Wiki

# Desktop Environments

Full desktop environments are not allowed in the `core` repository, as there is just no justification for them.

# Window Managers

At the moment, there are several window manager options, all of which are based on `wlroots`:

* [sway](https://swaywm.org/) - Wayland i3 clone, manual tiler
* [dwl](https://codeberg.org/dwl/dwl) - Kinda-sorta DWM for wayland, dynamic tiler
* [labwc](https://github.com/labwc/labwc) - Kinda-sorta openbox for Wayland, "standard" floating windows

dwl is an interesting case here, as it fits into the usage of `bpm` rather well for applying patches and tracking your builds locally.

In general, given we already have [wlroots](https://gitlab.freedesktop.org/wlroots/wlroots/) in the repo, window managers based on this are *generally* acceptable. Send a PR.

X11 window managers will not be accepted in `core` and belong in your own repository if you wish to use one.

## Supplemental programs

There are a handful of supplemental programs to go along with these window manager choices in `core`, such as:

* App launcher - [fuzzel](https://codeberg.org/dnkl/fuzzel)
* Notification daemon - [fnott](https://codeberg.org/dnkl/fnott)
* Terminal - [foot](https://codeberg.org/dnkl/foot)

## Panels

There is not currently a package for a "dwl panel". You may opt for something like the [bar patch](https://codeberg.org/dwl/dwl-patches/src/branch/main/patches/bar).

If you're using sway, you may use its builtin [sway-bar](https://man.archlinux.org/man/sway-bar.5.en) and add items to it with [i3blocks](https://github.com/vivien/i3blocks).

If you're using labwc, you may want a "more standard" panel to show your windows and whatnot. For this, [sfwbar](https://github.com/LBCrion/sfwbar) is in `core`.

# Login Managers

[lidm](https://github.com/javalsai/lidm) is in the `core` repository. If you wish to use this, install the `lidm` package. Once installed, configure it and enable its service.
