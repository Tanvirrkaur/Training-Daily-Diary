# Day 12 — Installing and Booting Metasploitable 2

## Daily objective
Import or create the Metasploitable 2 VM and verify that it boots.

## Background and concepts
Metasploitable 2 is commonly distributed as a prebuilt virtual-machine image. The import process depends on the hypervisor and image format. The VM should be configured with conservative resources and an isolated network adapter.

The first boot verifies that the image is usable and that the guest operating system starts. Login details should be handled privately and should not be committed to a public repository.

## Activities and topics covered
- Obtained the Metasploitable 2 image from a trusted educational source.
- Imported or created the VM in UTM using a compatible configuration.
- Reviewed CPU, memory, disk and network settings.
- Started the VM and checked the boot process.
- Logged in using the lab credentials supplied with the image.
- Reviewed the command prompt and basic system identity.

## Commands and practical reference
On the guest, inspect system and network information using available commands:

```bash
whoami
uname -a
ifconfig
```

If `ifconfig` is unavailable, try `ip addr`. Do not publish passwords or sensitive login details.

## Observations and learning outcome
The target VM is ready for network configuration once it boots and its interface can be inspected. Its insecure services must remain isolated.

## Daily summary
Record the actual import method, boot result and network adapter configuration. Keep credentials out of GitHub.


