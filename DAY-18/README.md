# Day 18 — Port Scanning Metasploitable 2 with Nmap

## Daily objective
Perform a controlled port scan of the authorized Metasploitable 2 target.

## Background and concepts
A TCP port scan checks selected ports to determine how the target responds. Nmap can perform different scan types and report states such as open, closed or filtered. Scan results depend on network reachability, firewall behaviour, timing and the selected scan method.

A scan should be limited to the approved target and should be documented with the exact command and time. A port being open is not by itself evidence of a vulnerability.

## Activities and topics covered
- Confirmed the Metasploitable 2 target address.
- Performed a controlled scan limited to the lab target.
- Reviewed the reported port states.
- Distinguished open ports from closed or filtered ports.
- Saved or noted the scan output for later service analysis.
- Avoided scanning external or unrelated addresses.

## Commands and practical reference
Example basic scan:

```bash
nmap <METASPLOITABLE_IP>
```

A broader TCP port range can be examined in the isolated lab when required:

```bash
nmap -p 1-1000 <METASPLOITABLE_IP>
```

Use only the actual lab target IP. Record the exact command used and do not invent a port list.

## Observations and learning outcome
Port scanning helps build an initial view of the target's network exposure. The results guide later service identification and security review.

## Daily summary
Record the exact scan command, target address and actual output. Add a short interpretation of the port states observed.


