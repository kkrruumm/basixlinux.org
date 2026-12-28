title: Basix Wiki

No, it's not an attack on the ecosystem. Secure boot is a wonderful bit of boot chain hardening when done correctly. Currently, [sbctl](https://github.com/Foxboron/sbctl) is provided in the repo to enable one to set up self-signed secure boot, and you should reference the documentation on the Github page for doing so.

Generally, on my own systems, I avoid Microsoft CA for secure boot as that kinda defeats the point. How this should be handled largely depends on your boot chain and your system- if your computer has a TPM, you may use it to read out checksums from the TPM eventlog for optionrom devices such as graphics cards (sbctl can do this for you).

Reasonable disclaimer here, don't soft-brick your system because your GPU firmware can no longer load. The effectiveness of this, of course, also depends on your motherboard vendor [not being stupid](https://kris.sh/posts/msi-motherboard-woes/). You should also set a BIOS passphrase if you choose to set this up.
