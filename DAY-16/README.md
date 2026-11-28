# Day 16 — Connectivity Testing: Ping from Metasploitable to Kali

## Daily objective
Test reachability in the reverse direction from Metasploitable 2 to Kali Linux.

## Background and concepts
Network communication should be checked in both directions because routing, firewall rules and interface settings can produce asymmetric results. A reply in one direction does not automatically guarantee that a request initiated in the reverse direction will succeed.

ICMP is useful for reachability checks, but some systems restrict echo requests. A failed ping should be investigated rather than treated as conclusive proof of a broken network.

## Activities and topics covered
- Confirmed Kali's current lab IP address.
- Opened a terminal in Metasploitable 2.
- Sent a limited ICMP test toward Kali.
- Compared the result with the previous day's Kali-to-target test.
- Reviewed possible firewall or route differences.
- Updated the network notes with the result.

## Commands and practical reference
```bash
ping -c 4 <KALI_IP>
```

Replace `<KALI_IP>` with the actual Kali lab address. Use the interface and route commands from Day 14 if the test fails.

## Observations and learning outcome
Bidirectional testing helps identify network path issues that may not be visible from a one-way test. This completes the basic connectivity phase.

## Daily summary
Record whether the reverse ping succeeded and compare it with the earlier test. Do not claim bidirectional connectivity unless both tests were actually performed.
