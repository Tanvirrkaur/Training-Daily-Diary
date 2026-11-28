# Day 08 — Shell Basics, Pipes and Redirection

## Daily objective
Learn how the shell runs commands and connects command input and output.

## Background and concepts
The shell interprets commands and launches programs. Standard input, standard output and standard error are the common streams used by command-line programs. Redirection sends output to files, while pipes pass the output of one command as input to another.

These features make it possible to create repeatable command workflows and preserve diagnostic output for later review.

## Activities and topics covered
- Reviewed command structure and arguments.
- Used output redirection to save command results.
- Appended output to an existing file.
- Used pipes to connect commands.
- Distinguished standard output and standard error.
- Discussed simple shell scripts as a way to automate repeated tasks.

## Commands and practical reference
```bash
echo "Linux practice" > practice.txt
echo "Second line" >> practice.txt
cat practice.txt
ls -la | less
ps aux | grep bash
```

`>` replaces a file's contents, while `>>` appends. Check the destination before using redirection.

## Observations and learning outcome
Shell redirection and pipes help create clear, repeatable workflows. Saving output is particularly useful for maintaining training evidence and troubleshooting records.

## Daily summary
Learned how to redirect output, append text and combine commands with pipes.

