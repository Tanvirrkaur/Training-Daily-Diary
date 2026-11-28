# Day 07 — Linux Package Management

## Daily objective
Understand package installation, updates and software inventory using APT.

## Background and concepts
Package management provides a structured way to install, update, remove and inspect software. Kali is based on Debian and commonly uses APT to work with configured software repositories. Package metadata describes available versions and dependencies.

Keeping packages updated helps obtain bug fixes and security updates, but updates should be performed with awareness of bandwidth, disk space and compatibility.

## Activities and topics covered
- Reviewed repositories and package indexes.
- Updated the local package metadata.
- Searched for a package.
- Inspected installed package information.
- Studied package installation and removal.
- Discussed why software should be obtained from trusted repositories.

## Commands and practical reference
```bash
sudo apt update
apt search <package-name>
apt show <package-name>
dpkg -l
```

A package installation can be performed with `sudo apt install <package-name>` after confirming the package name and source.

## Observations and learning outcome
APT simplifies software maintenance and helps keep a Linux system current. Package inventory is also useful when documenting the tools installed in a lab.

## Daily summary
Understood the package lifecycle and the difference between refreshing package indexes and upgrading installed software.
