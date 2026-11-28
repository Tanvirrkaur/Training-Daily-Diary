# Day 27 — Creating Custom Snort Detection Rules

## Daily objective
Develop and validate local Snort rules for selected traffic patterns.

## Background and concepts
Snort rules describe packet characteristics that should trigger an action such as an alert. A rule commonly contains an action, protocol, source and destination address/port fields, followed by options such as a message and unique Snort ID.

Rules should be scoped to the lab, have meaningful messages and use unique SIDs. A simple rule can be useful for validating the rule-loading path, while more advanced patterns require careful design and testing.

## Activities and topics covered
- Reviewed the general Snort rule structure.
- Created or prepared a local rule file.
- Started with a simple ICMP activity rule for validation.
- Checked that the active Snort configuration loads the local rule file.
- Reviewed unique SIDs, revision numbers and alert messages.
- Discussed how scan detection may require thresholds or tracking patterns over time.

## Commands and practical reference
Illustrative rule:

```text
alert icmp any any -> $HOME_NET any (msg:"LAB IDS - ICMP activity observed"; sid:1000001; rev:1;)
```

This is a starter example. Validate syntax against the installed Snort version and use a SID that does not conflict with other rules. It detects matching ICMP traffic; it does not mean every ICMP packet is malicious.

## Observations and learning outcome
Custom rules let the project define the traffic patterns that matter to the lab. Rule quality, scope and packet visibility affect alert usefulness.

## Daily summary
Implementation-day template: include the actual rules, SIDs, configuration validation output and a short explanation of each rule's intended match.


