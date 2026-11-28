# Day 19 — Nmap Service and Version Detection

## Daily objective
Learn how Nmap can identify services and attempt version detection on open ports.

## Background and concepts
A port number can suggest which application might be listening, but services can run on non-standard ports. Version detection sends probes and analyses responses to make an informed guess about the service and version.

Version detection is useful for inventory and security review, but results are not guaranteed to be exact. Banners may be hidden, modified or misleading. Findings should be verified before making security conclusions.

## Activities and topics covered
- Reviewed the open ports identified in the earlier scan.
- Studied the difference between port discovery and service identification.
- Used Nmap's service/version detection against the authorized target.
- Compared detected service names with port numbers.
- Discussed uncertainty and the need to verify service information.
- Saved actual output for the training record.

## Commands and practical reference
Example:

```bash
nmap -sV <METASPLOITABLE_IP>
```

This option attempts to identify services and versions. Run it only against the designated lab VM and record the actual output.

## Observations and learning outcome
Service/version detection adds context to a port scan. It helps the learner understand what software may be exposed and what should be investigated further.

## Daily summary
Record the exact command and the service/version details actually reported by Nmap. Do not fill in guessed versions.

