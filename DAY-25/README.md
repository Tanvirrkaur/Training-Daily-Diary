# Day 25 — Snort Installation and Version Verification

## Daily objective
Prepare the Snort monitoring component and verify the installed version.

## Background and concepts
Snort installation depends on the monitoring operating system and package repositories. Snort 2 and Snort 3 differ in configuration format and command-line options, so the installed version must be identified before following configuration instructions.

The monitoring component may run on a dedicated monitoring VM or another suitable system, provided its interface can observe the lab traffic. The chosen location and network path should be documented.

## Activities and topics covered
- Confirmed the operating system selected to run Snort.
- Checked package availability from the configured repositories or the official installation method.
- Installed Snort using the method appropriate to the selected system.
- Checked the version and identified the active configuration path.
- Located the rules directory and reviewed package-provided documentation.
- Kept the sensor within the isolated lab network.

## Commands and practical reference
On a Debian-based system, package discovery may begin with:

```bash
sudo apt update
apt search snort
```

If the package is available under the expected name:

```bash
sudo apt install snort
snort -V
```

The exact package name and installation process vary. Do not mix Snort 2 and Snort 3 instructions.

## Observations and learning outcome
Version verification prevents configuration errors caused by using commands or files from a different Snort release. The exact installation outcome must be recorded from the monitoring machine.

## Daily summary
Implementation-day template: fill in the installed version, OS, package source and actual configuration path after performing the installation.


