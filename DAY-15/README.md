# Day 15 — Connectivity Testing: Ping from Kali to Metasploitable

## Daily objective
Test whether Kali Linux can reach the Metasploitable 2 VM using ICMP echo requests.

## Background and concepts
The `ping` utility sends ICMP Echo Request messages and waits for Echo Replies. It is a simple way to test IP reachability. A successful reply indicates that the target responded to the request, but it does not prove that every service or port is reachable.

A failed ping can be caused by addressing errors, routing problems, a stopped VM, adapter configuration or ICMP filtering. The result should be interpreted alongside the network configuration.

## Activities and topics covered
- Confirmed the target's actual IP address.
- Opened a terminal in Kali Linux.
- Sent a limited number of ICMP echo requests to the target.
- Observed replies, packet loss and response time.
- Considered possible causes if no reply was received.
- Recorded the test outcome without assuming that a failed ping means the host is offline.

## Commands and practical reference
```bash
ping -c 4 <METASPLOITABLE_IP>
```

Replace `<METASPLOITABLE_IP>` with the address observed on the target VM. Stop a continuous ping with `Ctrl+C` if using a command without a count limit.

## Observations and learning outcome
Ping provides a basic reachability check from Kali to Metasploitable. It is a network-layer test, not a port scan or vulnerability test.

## Daily summary
Record the actual destination address, number of replies, packet loss and observed latency.

