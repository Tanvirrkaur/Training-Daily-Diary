# Day 28 — Live Snort Monitoring and Alert Logging

## Daily objective
Run Snort in monitoring mode and understand how alerts and logs are produced.

## Background and concepts
In live monitoring, Snort reads packets from the selected interface and evaluates them against the active configuration and rules. Alert output may be displayed in the terminal or written to a log location, depending on the configuration and command-line options.

The analyst should distinguish between packets captured by the sensor, packets that match a rule and the resulting alert record. A missing alert can occur because the packet was not visible, the rule did not match, or the configuration/output settings were incorrect.

## Activities and topics covered
- Started Snort using the command appropriate to the installed version.
- Selected the verified monitoring interface.
- Reviewed terminal output and log destinations.
- Checked timestamps, source and destination details and rule messages.
- Compared alert events with the activity being generated in the lab.
- Recorded any errors, warnings or missing packet visibility.

## Commands and practical reference
Before live monitoring:
- Confirm the configuration test passes.
- Confirm the local rules are loaded.
- Confirm the interface sees the lab packets.
- Use the Snort command syntax for the installed version.

Do not copy a command from a different Snort release without checking its options.

## Observations and learning outcome
Live monitoring demonstrates the core IDS workflow: receive packets, evaluate rules and produce alerts for analysis. Logs provide evidence for later review.

## Daily summary
Implementation-day template: paste sanitized terminal excerpts and record the actual interface, command, alert output and log location.

