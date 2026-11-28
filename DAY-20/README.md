# Day 20 — Exploring Exposed and Vulnerable Services

## Daily objective
Understand the security implications of services exposed by the Metasploitable 2 target.

## Background and concepts
A network service listens for requests on a port and provides a function such as remote login, file transfer or web access. Services may become risky when they are outdated, misconfigured, use weak authentication or expose unnecessary functionality.

Metasploitable 2 intentionally contains insecure services for education. The goal of this day is to identify and understand exposed services, not to compromise systems outside the lab. Service names and versions should be taken from actual scan output.

## Activities and topics covered
- Reviewed the service inventory produced by Nmap.
- Studied common service categories such as remote access, file transfer and web services.
- Discussed why unnecessary exposed services increase attack surface.
- Reviewed risks associated with outdated software and weak configurations.
- Connected service exposure with defensive recommendations such as patching, access control and disabling unused services.

## Commands and practical reference
Useful review commands:

```bash
nmap -sV <METASPLOITABLE_IP>
```

For a specific service, use a port only after confirming it appears in the actual scan:

```bash
nmap -sV -p <PORT> <METASPLOITABLE_IP>
```

Do not invent a service, port or version in the final report.

## Observations and learning outcome
Service enumeration helps explain the target's attack surface. The presence of an exposed service is a reason to assess configuration and necessity, not automatic proof of compromise.

## Daily summary
Document the services actually observed and explain at least one defensive measure relevant to each service category.

