# Day 04 — Basic Linux Commands: Part II

## Daily objective
Explore text viewing, searching, file inspection and command help.

## Background and concepts
Linux includes small utilities that can be combined to inspect and process text. Commands such as `head`, `tail`, `less`, `wc` and `grep` help users examine files without opening a graphical editor. The manual system provides built-in documentation for commands and their options.

## Activities and topics covered
- Viewed long files page by page.
- Displayed the first and last lines of sample files.
- Counted lines, words and characters.
- Searched for text patterns.
- Reviewed command syntax and options using help pages.
- Compared command output for small and larger files.

## Commands and practical reference
```bash
cat /etc/os-release
less /etc/os-release
head -n 5 /etc/os-release
tail -n 5 /etc/os-release
wc -l /etc/passwd
grep "root" /etc/passwd
man ls
ls --help
```

## Observations and learning outcome
Text utilities are useful when reviewing configuration files, system logs and command output. They also become useful when examining security alerts and network tool results.

## Daily summary
Learned to inspect and search text from the terminal and to consult built-in command documentation.
