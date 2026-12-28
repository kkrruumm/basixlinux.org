title: Basix Wiki

# Boot Chains and You

This is precisely why the install guide recommends just booting a UKI directly with your UEFI, if you are using a UEFI system.

Assuming encryption, usage of just a "raw" UKI means you have precisely *one* file on the disk exposed- which may be protected with self-signed secure boot as explained above. This protects your initramfs, kernel parameters, the kernel itself, the whole boot chain.

If you're using [Libreboot](https://libreboot.org/) or maybe even your own custom coreboot by chance, all the better- Libreboot's GRUB payload bakes GRUB into the firmware and means absolutely nothing on the disk needs to be unencrypted as your firmware can unlock it, and solves the same problem secure boot otherwise tries to. At this point, hardening becomes following their guide to prevent internal flashing and whatnot, and maybe some [nail polish and glitter](https://trmm.net/Glitter/) on your screws for intrusion detection.

If you're using GRUB in a more traditional sense- good luck.
