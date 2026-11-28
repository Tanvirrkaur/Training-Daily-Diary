# Day 03 — Basic Linux Commands: Part I

## Daily objective
Learn terminal navigation, directory listing and basic file operations.

## Background and concepts
The Linux command line provides direct access to the filesystem and system utilities. A command is generally entered as a program name followed by optional arguments. Paths may be absolute (starting from `/`) or relative to the current directory.

The filesystem is arranged as a directory tree. Users navigate this tree and perform operations according to their permissions.

## Activities and topics covered
- Practised checking the current directory.
- Listed files and directories, including hidden entries.
- Changed between directories using relative and absolute paths.
- Created directories and empty files.
- Viewed text-file contents.
- Practised copying, moving and removing sample files in a safe practice directory.

## Commands and practical reference
```bash
pwd
ls
ls -la
cd ~
mkdir practice
cd practice
touch notes.txt
cat notes.txt
cp notes.txt notes-copy.txt
mv notes-copy.txt revised-notes.txt
```

Use `rm` carefully. Confirm the path before deleting anything; avoid running destructive commands on system directories.

## Observations and learning outcome
These commands form the foundation of Linux terminal use. Understanding the current directory and file paths helps prevent accidental changes to the wrong files.

## Daily summary
Practised navigation, listing, creation, viewing, copying and moving files. Add the exact commands and observations from the terminal session.
