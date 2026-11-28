# Day 13 — Configuring a Shared Network Between Virtual Machines

## Daily objective
Configure a private virtual network that allows the lab VMs to communicate.

## Background and concepts
Virtual machines communicate through virtual network adapters connected to virtual switches or network modes. Common modes include NAT, bridged and host-only/shared networks. The exact behaviour depends on the hypervisor.

For this training, Kali and Metasploitable need a network arrangement that permits controlled communication while keeping the vulnerable target isolated. A successful VM-to-VM path should not expose Metasploitable to the public internet.

## Activities and topics covered
- Reviewed the network adapter settings for Kali Linux and Metasploitable 2.
- Compared NAT, bridged and host-only/private networking.
- Selected a private lab network mode supported by the hypervisor.
- Applied compatible network settings to both VMs.
- Restarted or reconnected adapters where necessary.
- Planned to verify addressing and connectivity on the next day.

## Commands and practical reference
Record the selected mode for each VM:

| VM | Adapter mode | Network name |
|---|---|---|
| Kali Linux | `<actual setting>` | `<actual network>` |
| Metasploitable 2 | `<actual setting>` | `<actual network>` |

Do not copy these placeholders into the final report; replace them with the real settings.

## Observations and learning outcome
A shared virtual network creates the communication path needed for later ping and Nmap exercises. Network mode selection must balance connectivity with isolation.

## Daily summary
Configured the virtual adapters for a private lab network. Add the actual mode and any troubleshooting steps performed.
