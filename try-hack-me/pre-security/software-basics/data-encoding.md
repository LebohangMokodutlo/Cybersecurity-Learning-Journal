# Data Encoding

**Path:** Pre Security
**Date completed:** 
**Time spent:** 45 min

## What this room covered
How computers encode characters from text into binary data, moving from ASCII and its limitations to Unicode and its three main encoding standards: UTF-8, UTF-16, and UTF-32. It also explored how Unicode supports not only languages from around the world, but also symbols such as chess pieces and emojis.

## Key concepts

**ASCII**
- An early character encoding standard used to map text characters to numeric values so computers can store and transmit them.
- Limited in how many characters it can represent, making it insufficient for covering all global alphabets and modern symbols.

**Unicode**
- Created to overcome ASCII's limitations by giving every character across the world's languages—as well as symbols like chess pieces and emojis—a unique code point.
- Uses three common encoding standards:
  - **UTF-8:** variable-width byte encoding (e.g., the white chess knight `♘` encodes as `0xE2 0x99 0x98`).
  - **UTF-16:** represented using 16-bit code units (e.g., `U+2658`).
  - **UTF-32:** fixed-width 32-bit encoding (e.g., `U+00002658`).

## What I did hands-on
Completed **Task 1 (Introduction)**, **Task 2 (ASCII)**, **Task 3 (Unicode)**, and **Task 4 (Conclusion)** using the AttackBox (`10.128.81.206`) and the room's built-in interactive tools:
- Used the **ASCII Character Encoder** to see how basic characters translate into binary/numeric representations.
- Used the **Unicode Character Encoder** to convert symbols across formats—for example, inspecting the white chess knight `♘`:
  - UTF-8: `0xE2 0x99 0x98`
  - UTF-16: `U+2658`
  - UTF-32: `U+00002658`
  - Decimal: `9816`
  - Hexadecimal: `00 00 26 58`
  - Binary: `0000 0000 0000 0000 0010 0110 0101 1000`
- *Reflection:* The room was fair and I didn't get stuck on anything. I learnt the importance of encoding as data travels from one system to another so computers can reliably represent, share, and interpret characters consistently across different platforms.

## Going further
- Understanding how text maps to bytes across ASCII, UTF-8, UTF-16, and UTF-32 helps make sense of raw data in logs, files, and network traffic.
- Next room suggested: **Python: Simple Demo**.
