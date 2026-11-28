# Day 05 — Linux File Permissions and Ownership

## Daily objective
Understand Linux permission bits, ownership and controlled access to files.

## Background and concepts
Linux permissions control which users may read, write or execute a file or directory. Each filesystem object has an owner, a group and permission settings for the owner, group and others.

The symbolic permissions are `r` (read), `w` (write) and `x` (execute). Numeric permissions use octal values: read is 4, write is 2 and execute is 1. For example, 755 means owner has 7 (read/write/execute), while group and others have 5 (read/execute).

## Activities and topics covered
- Inspected permissions using `ls -l`.
- Identified owner and group columns.
- Studied symbolic and numeric permission notation.
- Changed permissions on practice files.
- Reviewed ownership and group-management concepts.
- Discussed why excessive permissions create security risks.

## Commands and practical reference
```bash
ls -l
chmod 644 sample.txt
chmod 755 sample-script.sh
stat sample.txt
```

Ownership changes require appropriate privileges. Example syntax:

```bash
sudo chown user:group sample.txt
```

## Observations and learning outcome
Permissions provide a basic layer of local access control. Applying least privilege reduces the chance that an ordinary user or process can modify files unnecessarily.

## Daily summary
Understood read, write and execute permissions and practised changing permissions on non-critical sample files.

