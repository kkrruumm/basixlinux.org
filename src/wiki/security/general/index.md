title: Basix Wiki

# Miscellaneous bits

Try to adhere to the principle of least privilege. If a user doesn't need permissions for something, they shouldn't have them. This also applies to aplications- try to sandbox things where possible, [flatpak](https://flatpak.org/) is in the repo partially for this reason, though it's far from the best choice. You could also grab something like [conty](https://github.com/Kron4ek/Conty) to run applications out of, and sandbox it with bwrap. If you're using flatpak, please also grab [flatseal](https://flathub.org/en/apps/com.github.tchx84.Flatseal) and audit the permissions of everything you install from flathub, a lot of them are egregious.

Try to avoid running random software, and for fucks sake please stop blindly running `curl | bash` to install stuff. I would, of course, also recommend avoiding proprietary software as much as possible. If you must run proprietary software, please run it in a sandbox. You do not know what it may be doing to your computer.

OPSEC (Operations Security) is something a user should also keep in mind. If you have something to hide, don't talk about it. Practice good hygeine like using [ExifTool](https://exiftool.org/) to scrub EXIF data from images and such. ExifTool is in the Basix `core` repository.

Generally, I would suggest that it's not about giving away ZERO information to anything or anyone, but rather maintaining as much agency as possible over where that information goes.

Be wary of supply chain attacks. A lot of the modern programming world is unfortunately somewhat reliant on distribution methods largely out of the developers control. To be more specific, if you're going to install some garbage via npm or likewise, you should be very aware of what you're doing. Extra points if you put this stuff in a container, VM, or maybe even on a completely different machine on a different network or [VLAN](https://en.wikipedia.org/wiki/VLAN).

[Know your rights](https://www.eff.org/issues/know-your-rights).
