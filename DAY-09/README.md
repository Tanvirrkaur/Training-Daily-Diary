# Day 09 — Linux Networking Commands

## Daily objective
Inspect network interfaces, IP addressing, routes and listening sockets.

## Background and concepts
A network interface connects a system to a network. An IP address identifies an interface at the network layer, while a subnet mask or prefix indicates the network portion of the address. A routing table determines where packets should be sent.

Network troubleshooting begins by identifying the interface, address, route and relevant listening services. These checks are essential before attempting communication between virtual machines.

## Activities and topics covered
- Inspected network interfaces and assigned addresses.
- Reviewed the default route.
- Studied basic DNS lookup concepts.
- Examined active and listening sockets.
- Compared older and newer Linux networking utilities.
- Discussed the relationship between IP addresses, ports and protocols.

## Commands and practical reference
```bash
ip addr
ip route
ip link
ss -tuln
ping -c 4 127.0.0.1
```

Depending on the installation, `ifconfig` and `netstat` may also be available. `ip` and `ss` are the modern Linux utilities.

## Observations and learning outcome
Network configuration commands help establish whether a VM has an address and route before connectivity testing. They also help identify services listening on local ports.

## Daily summary
Learned to inspect interfaces, addresses, routes and listening sockets from the Linux terminal.

