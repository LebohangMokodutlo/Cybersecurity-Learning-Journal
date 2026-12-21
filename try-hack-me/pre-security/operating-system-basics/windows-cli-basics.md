# Windows CLI Basics

**Path:** Pre Security
**Date completed:** 
**Time spent:** 60 min

## What this room covered
What the Windows Command Line Interface (Command Prompt / `cmd.exe`) is, how to navigate directories and locate files from the terminal, and how to gather detailed system information on a Windows machine.

## Key concepts

**Windows CLI basics**
- The Windows Command Prompt (`cmd.exe`) lets you interact with the operating system by typing commands instead of clicking through the GUI.
- Directory paths use backslashes (`\`), starting from a drive letter such as `C:\` (e.g., `C:\Users\Administrator`).

**Core navigation and file commands**
- `cd`: changes the current working directory.
- `dir`: lists files and subdirectories in the current directory (the Windows equivalent of `ls` on Linux).
- `type`: displays the contents of a text file directly in the terminal (the Windows equivalent of `cat`).

**Gathering system information**
- `whoami`: shows the currently logged-in user and domain/computer context (e.g., `thmlab\administrator`).
- `hostname`: prints the computer's host name (e.g., `thmlab`).
- `systeminfo`: outputs comprehensive system configuration details, including:
  - OS details: name, version, manufacturer, configuration, build type, registered owner/organization, and original install date.
  - Hardware & system: system manufacturer, model, system type (e.g., `x64-based PC`), processor details, and BIOS version.
  - Paths & locale: Windows directory (`C:\Windows`), system directory (`C:\Windows\system32`), boot device, system/input locale, and time zone.
  - Memory: total and available physical memory, plus virtual memory (max size, available, in use) and page file location (`C:\pagefile.sys`).

## What I did hands-on
Completed all tasks on the lab's Windows Server 2019 Datacenter machine (`WindowsCLIBasics1.0-badr`, IP `10.129.162.230`), running **Administrator: Command Prompt**:
- **Task 2 (Navigating Files and Finding Your First File):** Practiced moving through directories and locating files via the command line.
- **Task 3 (Gathering System Information on Windows):** Ran `hostname` (`thmlab`) and `systeminfo` to inspect the machine's OS, hardware, boot, locale, and memory details (e.g., `Microsoft Windows Server 2019 Datacenter`, `10.0.17763 N/A Build 17763`, `Amazon EC2 t3.medium`, `4,036 MB` total physical memory).
- *Reflection:* Everything felt fairly comfortable and straightforward, with no major struggles across the room.

## Going further
- Comparing Linux CLI (`ls`, `pwd`, `cat`, forward slashes `/`) with Windows CLI (`dir`, `cd` with no args, `type`, backslashes `\`) makes switching between the two environments much easier.
- `systeminfo` is a quick baseline command for triage and enumeration whenever you land on an unfamiliar Windows host.
