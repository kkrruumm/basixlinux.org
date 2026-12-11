title: Basix Wiki

# Introduction

Install the `nftables` package and enable its service.

By default, a pretty typical workstation/server type configuration with ipv4 and ipv6 rules is shipped at `/etc/nftables.conf`.

This config, by default, will allow all outgoing traffic. However, it will block all incoming on all ports unless the machine in question is the one that instigated the exchange.

If you wish to host a service on your system or otherwise and expose it to a network, you must allow a port into the machine.

# Modifying the default firewall

Open `/etc/nftables.conf` in a text editor, make the desired changes, and restart the service.
