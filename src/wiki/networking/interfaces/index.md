title: Basix Wiki

# Introduction

Similar to the preamble on the [stab](/wiki/mounts) wiki page, another pain point I decided to do something about is network interface configuration.

At best, I find the frontend-to-dhcp-or-a-wireless-supplicant ecosystem to be rather inconsistently configured, let alone simple. Thus, [ntab](https://github.com/kkrruumm/ntab) was born.

This is a somewhat small shell script that enables the user to consistently define network interfaces without a daemon.

This also serves as a portable replacement for wg-quick.

If all you want is DHCP, you do not need this- you may simply install `dhcpcd` and enable its service if you wish.

# Requirements

You must have an `ip` implementation. Both implementations from busybox and iproute2 are acceptable.

If you wish to use this to handle wireguard, you must have `wg` from the `wireguard-tools` package.

If you wish to use DHCP, you must have either of dhcpcd or udhcpc. If both are available, dhcpcd will be preferred.

You *may* need `nft` from the nftables package in certain circumstances (read below). Though, you should ideally have this installed and firewalling anyway.

If you intend on using wireless, you must have `wpa_supplicant` installed.

# Usage

Most questions are likely answered by the readme on the [ntab repo](https://github.com/kkrruumm/ntab).

However, reiterating most of it here:

## Filesystem structure

`ntab` looks for interface definitions in, by default, `/etc/net.d`.

These interface definitions are just POSIX shell scripts that are sourced (executed) to set variables or define hook functions.

Given these files are run as root and may contain sensitive information such as wireless PSKs and/or wireguard keys, ntab will refuse to handle files that aren't only writable *and* readable only to root. In particular, your interface files should be `chmod 600`.

An example of this directory structure may be:

```
/etc/net.d
├── 10-br0
├── 20-eth0
└── 30-vpn-ca
```

...where they are run in the order they come in. Note the 10/20/30 at the start of the filenames.

There is no parallelization here, as this would create a bit of an "insane" degree of fragility.

## Options

Every option here is optional, anything unset by a file is empty, and values are never inherited from the environment:

* `iface` - interface name, this defaults to the filename minus its ordering number
* `noauto` - set this to skip this file on a plain `ntab up`, it only comes up when directly requested
* `create` - create the link first, this value is passed to `ip link add .. type`, e.g. `bridge`, `wireguard`, or `vlan id 10`; anything ntab creates here is deleted again on `down`.
* `parent` - parent link for `create`, e.g. `eth0` for a vlan
* `mac` - mac address
* `mtu` - mtu
* `master` - bridge or bond for this interface
* `link_opts` - anything else passed to `ip link set`
* `down` - set to configure the link but not bring it up
* `addr` - addresses, one per line, e.g. `192.168.1.10/24`; v4 and v6 addresses may be mixed
* `gateway` - default gateways, one per line, v4 or v6
* `routes` - extra routes, one per line, passed to `ip route add`; a route that names its own `table` keeps it.
* `dhcp` - set to get a lease via dhcpcd or udhcpc
* `slaac` - set to accept router advertisements (ipv6 autoconfig)
* `wifi` - networks, one `ssid passphrase` per line; earlier lines win when several are in range, leave the passphrase unset for an open network
* `wg_conf` - a `wg_setconf` style config file, must be owned by root and `chmod 600`'d like usual
* `wg_key` - wireguard private key
* `wg_port` - listen port
* `wg_peer` - peer public key
* `wg_endpoint` - peer endpoint, `host:port`
* `wg_allowed` - peer allowed IPs
* `wg_keepalive` - persistent keepalive interval
* `wg_psk` - peer preshared key
* `wg_table` - full tunnel routing through a routing table, a table number or `auto` to pick a free one

## Examples

- Loopback:
```
addr=127.0.0.1/8
```

- DHCP with SLAAC:
```
dhcp=1
slaac=1
```

- Static addressing, note the newlines:
```
addr='192.168.1.10/24
fd00::10/64'
gateway='192.168.1.1
fd00::1'
```

- Wireless, try home first, then a phone hotspot, and then an open network:
```
wifi='home hunter2 hunter2
phone thisisapassphrase
cafe'
dhcp=1
```

- A vlan:
```
iface=eth0.10
create='vlan id 10'
parent=eth0
addr=10.0.10.2/24
```

- A bridge with eth0 as its child, as two files:
```
# 10-br0
create=bridge
dhcp=1
```
```
# 20-eth0
master=br0
```

- A wireguard full tunnel:
```
create=wireguard
wg_key=...
wg_peer=...
wg_endpoint=somevpnprovider.org:51820
wg_allowed='0.0.0.0/0, ::/0'
wg_keepalive=25
wg_table=auto
addr=10.8.0.2/32
gateway=10.8.0.1
```

Everything required for a wireguard interface file may be pulled from a typical wireguard configuration file.

- A wireless network profile that only comes up when specifically requested and sets dns on the way up:
```
iface=wlan0
noauto=1
wifi='hotsignals crazygoodpassphrase'
dhcp=1

post_up() {
    printf '%s\n' 'nameserver 10.0.1.1' > /etc/resolv.conf
}
```

- A normal interface gateway entry with lower routing priority:
```
# 10-eth0
gateway='10.0.1.1 metric 2000'
```
This may be useful if you're USB tethering or likewise to another device:
```
# 40-usb0
noauto=1
dhcp=1
```

In the above example, `40-usb` may describe a USB tether from an Android device or whatever else. The priority of the normal default route thus needs to be lower, so when the tether is up, the system will choose that route over `eth0`.

Since these are just POSIX shell scripts, this can be "abused," for the benefit of the administrator.

Usage of these files is a bit arbitrary and completely unrestricted- if one desires to, they may for example set up hooks to automatically rsync to a server or something of the like when connecting to a particular network.

Interfaces to be created will, by default, be named as their file is sans its ordering number.

## Invocation/startup

When running `ntab up`, ntab will bring up all defined interfaces in `/etc/net.d` that are considered trusted (chmod 600 and owned by root) that aren't marked with `noauto`. This is what the `ntab` service does.

Running `ntab down` will do the same thing, in the reverse order.

If an interface *does* have `noauto` set, ntab will skip it. That particular interface may be brought up by running, e.g: `ntab up vpn-ca`, skipping its ordering number.

In order to enable automatically bringing up your defined interfaces, assuming usage of the nitro init, enable the `ntab` service. This will run a oneshot to bring up your interfaces.

## Hook functions

An interface file may define any or all of these functions, and will run them when it sounds like they will be run:

* `pre_up` - if this fails, the interface isn't brought up.
* `post_up`
* `pre_down`
* `post_down`

This can be pretty powerful, so get creative.

# Notes

With a strict `rp_filter` (`net.ipv4.conf.all.rp_filter=1`), the kernel will drop the handshake replies with a full wireguard tunnel. If `nft` is available from the `nftables` package, ntab will add a few mangle rules (ntab-iface tables) to fix this. If you do not have nftables installed, ntab will just warn you- figure out what you want to do or set `rp_filter` to `2` instead. iptables is unsupported.

SSIDs may not contain spaces, though passphrases may.

DNS isn't handled at the moment, use a `post_up` hook or your DHCP client.

Modifying interface files for interfaces that have already been configured is perfectly fine to do- state is kept in `/run/ntab`.
