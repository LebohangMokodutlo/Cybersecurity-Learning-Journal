# Linux CLI Basics

**Path:** Pre Security
**Date completed:** 
**Time spent:** 45 min

## What this room covered
How to get comfortable navigating and investigating a Linux system through the command-line interface (CLI). It covered moving around the filesystem, listing directory contents (including hidden files/directories starting with `.`), reading files, and completing a hands-on navigation mission to locate missing notes and flags.

## Key concepts

**Core navigation and inspection commands**
- `pwd`: prints the current working directory so you know exactly where you are.
- `ls`: lists files and folders in the current directory (e.g., `ls -la` reveals hidden files/directories starting with a dot, plus permissions, ownership, and timestamps).
- `cd`: changes directories (e.g., `cd ..` moves up one level, `cd .logs` enters a hidden directory, `cd archive` moves into a subdirectory).
- `cat`: reads and displays the contents of a file directly in the terminal.

**Hidden files and directories**
- In Linux, files and directories starting with a leading dot (`.`)—such as `.logs`—are hidden from standard `ls` output.
- Trying to navigate into a path without checking first (e.g., `cd logs/archive` instead of `cd .logs`) results in a `No such file or directory` error.

## What I did hands-on
Completed the **Navigation Mission: "Find the Missing Notes"** and system investigation on the lab machine (`ubuntu@tryhackme`, IP `10.129.172.254`):
- Moved between directories in the home folder using `cd ..` and inspected directory contents.
- Encountered a `No such file or directory` error when trying `cd logs/archive` directly from `~`, then navigated into the hidden `.logs` directory (`cd .logs`) and into `archive` (`cd archive`).
- Read `day1_report.txt` with `cat day1_report.txt` inside `~/.logs/archive` to retrieve the flag (`FLAG:END-OF-DAY1`).
- *Lesson learnt:* Always use `ls` to list the contents of the current directory **before** running `cd` or trying to read a file—this avoids failed attempts and guessing where you are in the directory structure.

## Going further
- Making `ls` (and `ls -la`) a habit before navigating saves time and ensures hidden directories or files aren't missed.
- Next room in the module: Windows CLI Basics.
