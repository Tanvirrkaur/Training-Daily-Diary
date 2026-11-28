# Day 23 — Introduction to Intrusion Detection Systems and Snort

## Daily objective
Understand IDS fundamentals and introduce Snort as the monitoring tool for the project.

## Background and concepts
An Intrusion Detection System (IDS) monitors activity and identifies patterns that may indicate suspicious behaviour. A Network IDS (NIDS) examines network packets. An IDS generally reports detections, whereas an inline Intrusion Prevention System (IPS) may take preventive action.

Snort is a rule-based network intrusion detection tool. It inspects packets visible to its sensor and compares them with configured rules. When traffic matches a rule, Snort can generate an alert containing information that helps an analyst investigate the event.

## Activities and topics covered
- Studied the purpose of IDS and NIDS.
- Compared IDS and IPS.
- Introduced Snort and its rule-based detection model.
- Reviewed the planned roles of Kali Linux, Metasploitable 2 and Snort.
- Discussed sensor placement and the need for packet visibility.
- Reviewed the purpose of configuration files, network variables, rule files and alert output.

## Commands and practical reference
Conceptual workflow:

```text
Kali Linux (authorized test traffic)
             |
             v
     Lab network traffic
             |
             v
       Snort sensor
             |
      Rules inspection
             |
             v
     Terminal alerts/logs
```

A sensor cannot detect packets that it does not receive. Virtual network design must provide visibility into the traffic under test.

## Observations and learning outcome
Snort connects the earlier networking exercises with a defensive monitoring use case. Alerts are indicators for investigation, not proof that a system was compromised.

## Daily summary
Introduced IDS concepts and planned the Snort lab architecture. This day documents the project discussion and design, not a completed installation or successful alert.

