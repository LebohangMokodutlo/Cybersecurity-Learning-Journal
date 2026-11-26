# Operating Systems: Introduction

**Path:** Pre Security
**Date completed:** 
**Time spent:** 

## What this room covered
What an operating system is, how privilege is separated between kernel space and user space, the core duties of an OS, and how it acts as a security foundation. It also covered the two ways of interacting with an OS (GUI and CLI), the main OS types and families, and a hands-on investigation of an unknown Ubuntu machine.

## Key concepts

**What an OS is**
- The core software that sits between the user, applications and the hardware, coordinating all system resources.
- Without it, every application would need direct control of the CPU, memory, files, devices and security, which would cause constant conflicts.

**Privilege layers**
- Kernel space: the privileged core of the OS. The kernel runs here with unrestricted access to the CPU, memory, storage and all hardware.
- User space: where regular applications run, with restricted access. Apps cannot touch hardware directly and must make a system call to ask the kernel to act for them (opening a file, playing audio, using Wi-Fi).
- This separation means one faulty app can't bring down the whole system.

**Core OS duties**
- Process management: creates, schedules, prioritises and terminates programs, deciding how much CPU time each gets.
- Memory management: allocates RAM to processes, isolates their memory from each other, reclaims it on close, and uses virtual memory when RAM runs low.
- File system management: organises files into directories and handles names, paths, permissions and metadata.
- User management: handles accounts, authentication and permissions to control who can access what.
- Device management: loads drivers and provides a common interface so apps don't need to know the specific hardware.

**OS security basics (before any antivirus or firewall)**
- Authentication: verifying who you are (passwords, biometrics).
- Permissions: controlling what each user and app can read, write or execute.
- Isolation: keeping each process in its own protected space.
- System protection: guarding critical system files and settings from unauthorised changes.

**Interfaces**
- GUI: windows, icons and menus. Easy to use, point and click.
- CLI: typed commands. More precise, powerful and fast, but you need to know the syntax.

**OS types and examples**
- Desktop: Windows, macOS, Linux distributions (Ubuntu, Debian, Fedora).
- Server: headless, built for uptime and remote access. Windows Server, Linux (Ubuntu Server, Debian, Red Hat), Unix (AIX, Solaris).
- Mobile: Android, iOS. Touch-based, power efficient, app sandboxing.
- Embedded and IoT: tiny footprint on limited hardware. Embedded Linux (OpenWrt, Yocto) and real-time OSes (FreeRTOS, VxWorks, QNX) for tasks needing guaranteed response times.
- Virtual and cloud: lightweight and scalable. Ubuntu LTS, Amazon Linux, Rocky Linux, plus container-optimised options like Alpine and Bottlerocket.
- Different environments value different things (ease of use, uptime, battery life, size), so no single OS fits every job.

## What I did hands-on
Investigated an unknown Ubuntu MATE machine from the lab:
- Opened the System Monitor ("About This Computer") to read the OS version and the hardware specs, including allocated memory.
- Checked the File Systems tab to identify the filesystem type of the root device.
- Browsed the home directories from the desktop to see which user accounts exist, then searched one user's Documents folder and found a note containing the flag.

## Going further
- A system call is the bridge between user space and kernel space. Security tools such as EDR and sandboxes commonly monitor system calls to spot suspicious behaviour, since malware also has to go through the kernel to do anything meaningful.
- Permissions and user management are the OS-level basis of least privilege, which comes up constantly in security work.
- Next rooms in the module: Windows Basics, Linux CLI Basics and Windows CLI Basics.
