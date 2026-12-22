# Data Representation

**Path:** Pre Security
**Date completed:** 
**Time spent:** 45 min

## What this room covered
How computers represent and store numeric values and colors in memory. It covered the four main number systems (decimal, binary, octal, and hexadecimal), bits and bytes, and how RGB colors are encoded using hexadecimal values.

## Key concepts

**Bits and bytes**
- Bit: short for binary digit; the smallest unit of data, holding a value of either `0` or `1`.
- Byte: on modern systems, a group of 8 bits (also referred to as an *octet*).

**Number systems**
- Decimal (Base-10): the everyday numbering system we use (digits `0`–`9`).
- Binary (Base-2): the system computers use natively to represent two states, encoded as `0` and `1`.
- Hexadecimal (Base-16): groups every 4 binary digits (bits) into a single hex digit ranging from `0` to `F`.
- Octal (Base-8): groups every 3 binary digits (bits) into a single octal digit ranging from `0` to `7` (less commonly encountered on modern computer systems).

**Representing colors**
- Hex color: represents a color as a combination of red, green, and blue (RGB).
- Assigning one byte (8 bits / two hex digits) to each primary color gives more than 16 million possible color combinations (e.g., `FF FF FF` in hex equals `16,777,215` in decimal).

## What I did hands-on
Completed the tasks across **Task 1 (Introduction)**, **Task 2 (Representing Colors)**, **Task 3 (Numbers: From Decimal to Hexadecimal)**, and **Task 4 (Conclusion)** using the built-in interactive tools:
- Used the **Color Decoder** to explore how RGB values map to hexadecimal color representations.
- Used the **Base Converter** to translate values across decimal, binary, octal, and hexadecimal—for example, confirming that the maximum 3-byte (24-bit) value `16,777,215` (decimal) converts to `1111 1111 1111 1111 1111 1111` (binary), `77,777,777` (octal), and `FF FF FF` (hexadecimal).

## Going further
- Understanding binary, bytes, and hexadecimal is foundational for reading memory dumps, packet captures, file signatures (magic bytes), and encoded payloads in security work.
- Next room in the module: **Data Encoding** (exploring how alphabets from various languages and emojis are stored as bits).
