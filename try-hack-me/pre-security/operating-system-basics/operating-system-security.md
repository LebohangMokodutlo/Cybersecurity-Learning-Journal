# Operating System Security

**Path:** Pre Security
**Date completed:** 
**Time spent:** 60 min

## What this room covered
An introduction to operating system security concepts, common real-world examples of OS security mechanisms, and a practical hands-on demonstration of SSH authentication and privilege escalation on a Linux machine.

## Key concepts

**Introduction to Operating System Security**
- Protecting an operating system involves controlling who can access it, what actions they can perform, and keeping sensitive system files and credentials safe.
- Users and administrators must be careful about what they type into the terminal, as commands and accidentally entered credentials can be recorded in plain text.

**Command History & Credential Exposure**
- `history`: displays previously executed commands in the shell session.
- Because shell history is saved to disk, accidentally typing a password directly into the command line (for example, right after running `su - root` instead of waiting for the password prompt) exposes it in plain text to anyone who inspects `history`.

**Switching Users & Remote Access**
- SSH (Secure Shell): enables secure, encrypted remote authentication to a Linux host.
- `su - root`: switches to the root (superuser) account with its environment loaded, provided you have the root password.
- `whoami`: verifies the currently active user account.

## What I did hands-on
Completed all three tasks (**Task 1: Introduction to Operating System Security**, **Task 2: Common Examples of OS Security**, and **Task 3: Practical Example of OS Security**) using the AttackBox (`10.128.81.206`) against the lab machine (`Beginner - OS Security v1--badr`, IP `10.128.181.221`):
- Logged in as the standard user `johnny` and ran `history` to inspect previously executed commands.
- Spotted the root password (`happyHack!NG`) recorded in plain text right after a `su - root` entry in the command history.
- Switched to the root account with `su - root` using the discovered password.
- Listed the contents of `/root` (`ls /root`) and read the flag file with `cat /root/flag.txt` to retrieve `THM{YouGotRoot}`.
- *Lesson learnt:* The room felt fair and straightforward—I didn't get stuck anywhere—but Task 3 really proved just how important the `history` command is for both enumeration and understanding why accidentally typing passwords on the CLI is a security risk.

## Going further
- Always double-check command history when enumerating a compromised or unfamiliar Linux host—users frequently leak passwords, API keys, or file paths.
- From a defensive standpoint, treat shell history files (e.g., `~/.bash_history`) as sensitive data and avoid passing secrets directly as command-line arguments.
