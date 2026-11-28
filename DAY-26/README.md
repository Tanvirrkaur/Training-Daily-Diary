# Day 26 — Snort Network Configuration and Sensor Interface

## Daily objective
Configure the monitoring network variables and identify the interface used for packet inspection.

## Background and concepts
Snort configuration defines how the sensor processes traffic, which network ranges are treated as protected and which rule files are loaded. A variable such as `HOME_NET` should reflect the actual protected lab network or host scope for the project.

The selected interface must receive the packets of interest. If Snort is attached to an interface that cannot see the Kali-to-Metasploitable traffic, an absence of alerts may be caused by missing visibility rather than incorrect rules.

## Activities and topics covered
- Inspected the monitoring machine's interfaces and addresses.
- Identified the interface connected to the lab segment.
- Reviewed the Snort configuration file for the installed version.
- Checked the `HOME_NET` and related network variables.
- Reviewed how the local rules file is included.
- Backed up configuration before editing.
- Planned a packet-visibility check before rule evaluation.

## Commands and practical reference
Linux interface inspection:

```bash
ip addr
ip route
```

A Snort 2 configuration test commonly follows this pattern:

```bash
sudo snort -T -c /etc/snort/snort.conf
```

This is a Snort 2-style example only. Verify the path and syntax for the installed release. Snort 3 uses different configuration conventions.

## Observations and learning outcome
Network configuration and sensor placement determine what Snort can inspect. Correct rules cannot compensate for a sensor that does not receive the packets.

## Daily summary
Implementation-day template: record the actual interface, network variable values, configuration test result and any topology changes.

