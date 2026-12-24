# What is Networking?

**Path:** Pre Security (Network Fundamentals)
**Date completed:** 
**Time spent:** 30 min

## What this room covered
An introductory look at computer networking and why it matters in cybersecurity, covering what a network is, how the Internet connects networks globally, how devices are identified on a network, and how `ping` (ICMP) tests reachability and round-trip latency.

## Key concepts

**What a network is**
- Two or more connected devices that can exchange data and share resources.
- Everyday examples include home Wi-Fi, hotel/public Wi-Fi, and enterprise networks.

**The Internet**
- A global "network of networks" linking millions of private, public, academic, business, and government networks together.

**Identifying devices on a network**
- Devices need unique identifiers so traffic can be routed to the right destination (such as IP addresses for network-layer routing).

**Ping (ICMP)**
- Uses ICMP (Internet Control Message Protocol) echo requests and replies to test whether a remote host is reachable and measure round-trip time (RTT) and packet loss.
- Example output from the lab terminal: `ping -c 4 8.8.8.8` sent 4 packets, received 4 (0% packet loss), with RTT min/avg/max of `8.132 / 9.428 / 10.957 ms`.

## What I did hands-on
Worked through **Task 1 (What is Networking?)**, **Task 2 (What is the Internet?)**, **Task 3 (Identifying Devices on a Network)**, and **Task 4 (Ping (ICMP))** in the interactive lab (currently at 90% room progress heading into Task 5):
- Used the **Send A Ping** terminal widget to run `ping -c 4 8.8.8.8` and verified connectivity along with the flag (`THM{I_PINGED_THE_SERVER}`).
- Checked the **Free Hotel Wifi** and **Network Ping** panels (noting the reCAPTCHA connection message when trying to load the challenge).

## Going further
- `ping` is a quick first check for connectivity, though firewalls or ICMP filtering can sometimes block replies even when a host is online.
- Next room in the module: **Intro to LAN** (Task 5).
