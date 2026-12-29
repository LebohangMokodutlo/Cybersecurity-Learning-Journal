# OSI Model

**Path:** Pre Security (Network Fundamentals)
**Date completed:** 2026-12-29
**Time spent:** 30 min (estimated room duration)

## What this room covered
The fundamental 7-layer OSI (Open Systems Interconnection) networking framework that determines the stages in which data is handled, encapsulated, and transmitted across a network. It walked through each layer from Physical to Application, followed by a practical dungeon-escape game and a pointer to the next room on packets and frames.

## Key concepts

**The 7 OSI Layers**
- **Layer 7 — Application:** User-facing network services and protocols where applications interact with the network.
- **Layer 6 — Presentation:** Data formatting, translation, encoding/decoding, and compression/encryption representation.
- **Layer 5 — Session:** Establishes, manages, and terminates communication sessions between endpoints.
- **Layer 4 — Transport:** End-to-end delivery, segmentation, reliability, and flow control.
- **Layer 3 — Network:** Logical addressing and routing of packets across interconnected networks.
- **Layer 2 — Data Link:** Node-to-node framing, MAC addressing, and local link error detection.
- **Layer 1 — Physical:** Raw transmission of bits over physical media (cables, fiber, wireless signals).

## What I did hands-on
Completed Tasks 1–9 (96% overall room progress heading into Task 10) on TryHackMe (`Pre Security > Network Fundamentals > OSI Model`):
- Reviewed all 7 OSI layers (Tasks 1–8).
- Completed **Task 9 (Practical - OSI Game / OSI Dungeon)**, escaping the dungeon in **19.61 seconds** and earning the flag `THM{OSI_DUNGEON_ESCAPED}`.
- Reached **Task 10 (Continue Your Learning: Packets & Frames)** to wrap up the room.

## Going further
- Connect each OSI layer to real-world troubleshooting and security tooling (e.g., inspecting frames vs. packets, firewall rules at Layer 3/4, TLS at Layer 6, HTTP/API abuse at Layer 7).
- Next room in the module: **Packets & Frames**.
