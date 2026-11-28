# Day 17 — Introduction to Nmap

## Daily objective
Understand Nmap and its role in authorized host discovery and network reconnaissance.

## Background and concepts
Nmap (Network Mapper) is a network exploration and security auditing utility. It can identify hosts, examine selected TCP or UDP ports and attempt to identify services and versions. It is commonly used by administrators to understand which systems and services are exposed.

A port is a logical communication endpoint. TCP and UDP use port numbers to direct traffic to applications. Nmap results must be interpreted carefully: a port reported as open indicates that a service accepted or responded to a probe, not that the service is necessarily vulnerable.

## Activities and topics covered
- Studied the purpose of network reconnaissance.
- Reviewed the difference between host discovery and port scanning.
- Learned the meaning of open, closed and filtered port states.
- Reviewed TCP and UDP at a basic level.
- Checked whether Nmap was available in Kali.
- Discussed authorization and scope before scanning.

## Commands and practical reference
```bash
nmap --version
nmap --help
```

Only scan systems you own or have explicit permission to assess. The Metasploitable VM is the designated target for this training.

## Observations and learning outcome
Nmap provides structured information about hosts and exposed services. Understanding its output is more important than simply running scan commands.

## Daily summary
Understood the basic purpose of Nmap and the meaning of common port states.

ng:
- What I learned:
