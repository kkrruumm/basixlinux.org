title: Basix Wiki

# Disk Encryption

Do it.

Generally, I recommend at least bumping `itertime` when you encrypt your drive- `10000`, or 10 seconds, is probably a fine target *in general*. As a TL;DR, the higher this value is, the longer brute forcing the drive should take. The value here is equivalent tot he amount of time it takes this LUKS container to unlock, or "iterate." Of course, the longer you're willing to wait here, the better. Keep in mind that this is calculated for the CPU it's run against, so if you're still rocking a Pentium 4, you may want to jack this up quite a lot. If the drive is unlocked by a system with a faster CPU, it will iterate quicker. The goal with this is to slow down the process of brute forcing.

Obviously, please use an actually good passphrase. I also recommend the usage of the `argon2id` KDF.

Depending on how your setup is, it's also possible to [detatch your luks headers](https://linuxconfig.org/how-to-use-luks-with-a-detached-header), which should net you plausible deniability that data exists on the drive at all as long as you keep the header hidden somewhere- DIY a "yubikey" by putting your header on a flash drive, whatever. Get creative.
