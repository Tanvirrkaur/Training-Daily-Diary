# Day 11 — Introduction to Metasploitable 2

## Daily objective
Understand the purpose of Metasploitable 2 as an intentionally vulnerable training target.

## Background and concepts
Metasploitable 2 is a deliberately vulnerable Linux virtual machine designed for security education and controlled testing. It contains outdated or insecure services so learners can study network exposure and security weaknesses in a lab.

Because the VM is intentionally insecure, it must be treated as an isolated target. It should not be connected to a public or untrusted network. Its role in this training is to provide a destination for authorized connectivity and service-discovery exercises.

## Activities and topics covered
- Studied the purpose of intentionally vulnerable training systems.
- Reviewed the role of Metasploitable 2 in a virtual lab.
- Compared the Kali workstation and the vulnerable target.
- Discussed isolation and authorization requirements.
- Planned how the target would be connected to Kali through a private virtual network.

## Commands and practical reference
No scanning is required on the introduction day. The key planning points are:
- Keep the target isolated.
- Record the hypervisor network mode.
- Use only the target VM's lab IP for later exercises.
- Never scan unrelated networks.

## Observations and learning outcome
Metasploitable 2 provides a safe educational target when it is kept within a controlled lab. Understanding its purpose and risks is necessary before booting it.

## Daily summary
Understood why a deliberately vulnerable VM is useful for learning and why network isolation is essential.
