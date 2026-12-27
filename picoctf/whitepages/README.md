# picoCTF 2019 — WhitePages

- **Platform:** CyLab Security Academy (picoCTF 2019)
- **Category:** Forensics
- **Difficulty:** Medium
- **Tools Used:** `wget`, `file`, `xxd`, Python 3 (or CyberChef)

## 1. Challenge Overview

We are given a link to a text file (`whitepages.txt`) that appears completely blank when opened normally. The goal is to inspect the file and extract the hidden flag.

## 2. Initial Analysis

First, we download the file locally:

```bash
wget -O whitepages.txt "https://challenge-files.cylabacademy.net/library/4a463561643f2cc25e74665dadd7ca654a9b828dc7a5b9239a8000ab4179c57e/whitepages.txt"
```

Printing the file with `cat` shows nothing visible, yet the file size is non-zero—indicating that it contains invisible or whitespace characters. To inspect the file type and raw bytes, we run:

```bash
file whitepages.txt
xxd whitepages.txt | head
```

`file` identifies `whitepages.txt` as **UTF-8 Unicode text**.

## 3. Identifying the Encoding

Inspecting the hex dump from `xxd` reveals that the entire file consists of only two repeating byte sequences:

1. `e2 80 83` — Unicode **EM Space** (`U+2003`, 3 bytes)
2. `20` — Standard **ASCII Space** (`0x20`, 1 byte)

Because only two distinct characters are used throughout the file, this strongly points to **binary encoding** (`0` and `1`) via whitespace steganography.

## 4. Solution (Decoding)

To decode the hidden message:

1. Read `whitepages.txt` in binary mode (`rb`).
2. Replace every Unicode EM Space (`\xe2\x80\x83`) with `0` and every ASCII Space (`\x20`) with `1`.
3. Split the resulting bitstring into 8-bit chunks (1 byte each) and convert them to ASCII characters.

```python
with open("whitepages.txt", "rb") as f:
    data = f.read()

data = data.replace(b"\xe2\x80\x83", b"0")
data = data.replace(b"\x20", b"1")

bits = "".join(chr(c) for c in data if c in b"01")
text = "".join(chr(int(bits[i:i+8], 2)) for i in range(0, len(bits), 8))
print(text)
```

*(Alternative: The same decoding can be done in **CyberChef** using `Find / Replace` to map `\u2003` → `0` and `\x20` → `1`, followed by `From Binary`.)*

Running the script prints the hidden text along with the flag at the bottom:

```text
academy{*******************}
```

## 5. Key Takeaways

- **Do not trust visual inspection:** Files that look empty in a text editor or terminal (`cat`) can still conceal data using non-printing or Unicode whitespace characters (**whitespace steganography**).
- **Inspect at the byte level:** In forensics and DFIR investigations, checking file size alongside `file` and `xxd` / `hexdump` quickly exposes hidden encodings, invisible characters, or obfuscated payloads.
