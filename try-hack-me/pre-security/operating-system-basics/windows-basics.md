# Windows Basics

**Path:** Pre Security
**Date completed:** 
**Time spent:** 45 min

## What this room covered
How to navigate the Windows operating system, authenticate with different user account types, manage files and folders using File Explorer, and inspect system details with built-in tools. It also covered configuring and securing Windows, including running scans with Windows Security to identify and handle malicious files.

## Key concepts

**Evolution of Windows**
- Early Microsoft computers ran MS-DOS, a command-line interface where users typed commands instead of clicking icons.
- In 1985, Microsoft released Windows 1.0, a graphical user interface (GUI) built on top of DOS that introduced windows, menus, and mouse controls.
- Over time, Windows evolved from a shell over DOS into a complete modern desktop and server operating system.

**Logging in and authentication**
- Before accessing the Desktop, users must authenticate (password, PIN, or another verification method) to verify their identity.
- Permissions determine what files, settings, and system functions each account can access.
- Common account types:
  - Guest: restricted, temporary access with minimal permissions and no ability to change system settings.
  - Standard: everyday use (running apps, changing personal settings) without system-wide changes.
  - Administrator: full control over the system, including software installation, configuration changes, and user management.

**The Windows Desktop**
- Desktop: the main workspace where files, folders, and shortcuts live (including the Recycle Bin and frequently used apps).
- Taskbar: the control strip providing access to the Start menu, Search, Task View, pinned applications/folders, network and audio settings, date/time, and notifications.
- Start menu: the primary hub for accessing apps, files, folders, settings, and power options (log out, restart, power off).

**Built-in tools and apps**
- Everyday utilities ship with Windows and are available immediately via the Start menu or search bar, such as Notepad (text editing), File Explorer (file navigation and management), Calculator, and Paint.
- Settings → About your PC: gives an overview of security, device specifications (device name, installed RAM), and Windows specifications (OS edition and version).

**File exploration and management**
- Windows uses a hierarchical folder structure (folders inside folders) to keep data organised.
- Common primary directories include Desktop, Documents, and Downloads, with subfolders grouping related files.
- File Explorer shows the full directory path in the address bar (e.g., `C:\Users\Administrator\Desktop\TryHatMe Onboarding`), lists folder contents, provides view/share/edit options, and includes a built-in search bar.

## What I did hands-on
Explored the lab's Windows Server 2019 Datacenter machine (logged in automatically as Administrator):
- Opened **About your PC** from the Desktop shortcut to check Device specifications (device name `TryHatMe`, `4.00 GB` RAM) and Windows specifications (installed OS version).
- Navigated to the `TryHatMe Onboarding` folder on the Desktop via File Explorer and read `Welcome.txt` to retrieve the flag.
- Used **Windows Security** to scan for a malicious file.
  - *Troubleshooting note:* Running a full scan instead of a custom scan didn't give the expected result, and refreshing the room didn't fix it either. Restarting the lab machine and running the custom scan again resolved the issue and returned the expected answer.

## Going further
- Windows Server 2019 shares the same core desktop concepts as newer Windows versions, though visual layouts may differ slightly.
- Administrator accounts bypass standard permission restrictions, which is convenient in a lab but risky for everyday use—applying least privilege means using a Standard account day-to-day.
- Next rooms in the module: Linux CLI Basics and Windows CLI Basics.
