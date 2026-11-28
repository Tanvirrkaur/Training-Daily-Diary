# Day 29 — Controlled Traffic Testing from Kali Linux

## Daily objective
Generate authorized test traffic inside the isolated lab and compare it with Snort alerts.

## Background and concepts
Testing should use repeatable, low-impact traffic directed only at the designated Metasploitable 2 VM. Each test needs a known source, destination, traffic type and expected observation. A test result is meaningful only when the sensor can be shown to have received the relevant packets.

A port scan may not trigger an alert unless a suitable scan-detection rule or detection component is configured. Do not assume that any TCP connection is malicious or that every scan pattern will be detected.

## Activities and topics covered
- Confirmed that the test target was Metasploitable 2.
- Verified the actual IP addresses and sensor visibility.
- Generated a small ICMP test from Kali.
- Performed an authorized TCP/service connection test where appropriate.
- Conducted a limited scan only against the isolated lab target.
- Compared each activity with Snort's alert output.
- Recorded detections, non-detections and possible false positives.

## Commands and practical reference
Example ICMP test:

```bash
ping -c 4 <METASPLOITABLE_IP>
```

Example limited Nmap test against the lab target:

```bash
nmap -p 1-1000 <METASPLOITABLE_IP>
```

Replace the placeholder with the verified lab IP. Record the exact command actually used. Do not scan public or third-party networks.

## Observations and learning outcome
Controlled testing connects a known traffic event with the sensor's observed packets and generated alerts. The result should be documented honestly, including missed detections.

## Daily summary
Implementation-day template: complete the test table with actual results and attach corresponding Kali and Snort terminal evidence.


