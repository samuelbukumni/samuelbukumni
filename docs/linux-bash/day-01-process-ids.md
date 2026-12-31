# Day 1 — Linux Processes and Process IDs

Date: 1 January 2027

## What I learned

A process is a running instance of a program. When I open a terminal, the shell running inside it is a process. Opening another terminal starts another shell process.

Every process gets a process ID, usually shortened to PID. The PID helps Linux identify and manage that running process.

In Bash, `$$` expands to the PID of the current shell:

```bash
echo $$
```

Running the command in two terminals should print two different numbers because each terminal has its own shell process.

## Commands to practise

```bash
# Print the current shell's PID
echo $$

# Show processes connected to this terminal
ps

# Show a wider process list
ps aux | head
```

## My explanation

Two terminals do not share one PID because they are not the same shell. Each terminal starts a separate shell process, and Linux gives each process its own identity.

## Next step

Run `echo $$` in two terminals on Linux Mint and record both numbers here.
