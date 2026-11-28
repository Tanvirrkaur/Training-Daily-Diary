# Day 02 — Installing Kali Linux on UTM

## Daily objective
Create a Kali Linux virtual machine and complete its initial setup.

## Background and concepts
Kali Linux is a Debian-based Linux distribution used for cybersecurity education, penetration testing and security assessment. In this training diary it serves as the Linux workstation for terminal learning, network configuration, authorized network discovery and later Snort-related lab testing.

A VM needs suitable resources and compatible installation media. Architecture compatibility is important: the guest image must be suitable for the host and virtualization configuration.

## Activities and topics covered
- Obtained the appropriate Kali Linux installation image.
- Created a new virtual machine in UTM.
- Selected the appropriate virtualization/emulation configuration for the downloaded image.
- Allocated CPU, RAM and virtual disk capacity based on available host resources.
- Attached the installation media and followed the operating-system installation prompts.
- Completed initial boot and reviewed the Kali desktop and terminal.
- Confirmed that the VM could shut down and restart normally.

## Commands and practical reference
Useful first checks inside Kali:

```bash
whoami
uname -a
cat /etc/os-release
pwd
```

These commands identify the current user, kernel/system information, distribution details and current working directory.

## Observations and learning outcome
The Kali VM provides the main Linux environment for the training. The first boot and system checks establish that the guest operating system is available before command-line practice begins.

## Daily summary
Record the actual Kali image architecture, VM resources and installation outcome. Do not assume a particular amount of RAM or storage if it differs from the configuration used.
