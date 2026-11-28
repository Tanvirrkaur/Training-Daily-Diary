# Day 06 — Users, Groups and Process Management

## Daily objective
Learn basic account, group and process administration.

## Background and concepts
Linux is a multi-user operating system. User accounts identify people or services, while groups make it easier to assign shared access. Processes are running instances of programs. Process information helps administrators understand system activity and troubleshoot resource use.

The root account has extensive privileges. `sudo` allows permitted users to run selected commands with elevated privileges. Privileged commands should be used only when necessary.

## Activities and topics covered
- Reviewed user and group concepts.
- Inspected the current user and group memberships.
- Studied account-management commands.
- Listed running processes.
- Reviewed process IDs and resource usage.
- Discussed safe use of `sudo` and the risks of unnecessary root access.

## Commands and practical reference
```bash
whoami
id
groups
ps aux
top
pgrep bash
```

Account-management commands such as `useradd`, `usermod`, `passwd` and `groupadd` require care and may need administrator privileges. Practise only with test accounts in a controlled VM.

## Observations and learning outcome
User and process management are important for Linux administration and security monitoring. Knowing which account owns a process can help explain system behaviour.

## Daily summary
Learned how Linux identifies users and groups and how to inspect active processes.

