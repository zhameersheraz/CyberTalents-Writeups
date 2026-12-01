# JPG Magic — CyberTalents Writeup

**Challenge:** JPG Magic  
**Category:** General Information  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 2913  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** FF D8  

---

## Description

*"You are doing some file analysis and you need to verify the magic byte of JPEG image. Do you know the first 2 bytes of JPEG format"*

**Flag Format:** XX XX

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| Challenge name | JPG Magic — referring to magic bytes of a JPG/JPEG file |
| Description | Find the first 2 bytes of the JPEG format |
| Flag format | XX XX — two hex bytes separated by a space |

### Step 2: Understanding Magic Bytes

Every file format has a unique sequence of bytes at the beginning called **magic bytes** (also known as **file signatures**). These bytes identify what type of file it is — regardless of the file extension. Key facts:

- 🔍 Magic bytes are used by tools like `file`, `xxd`, and `hexdump` in Linux to identify file types
- 🖼️ JPEG files always start with the bytes **`FF D8`** — this is the universal JPEG signature
- 🔢 The full JPEG signature is actually `FF D8 FF` but the challenge asks for only the **first 2 bytes**
- 🛡️ In forensics and malware analysis, checking magic bytes is essential — attackers often rename files to disguise them (e.g. renaming a `.exe` to `.jpg`) but the magic bytes reveal the true file type
We can verify this in Kali using Python:

![Terminal session showing the solve](assets/JPG-Magic/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ python3 -c "    
magic = bytes([0xFF, 0xD8])    
print('JPEG magic bytes:', ' '.join(f'{b:02X}' for b in magic))    
"    
JPEG magic bytes: FF D8    
     
```

Or using `xxd` on any JPEG file:

```bash
     
┌──(zham㉿kali)-[~]    
└─$ xxd image.jpg | head -1    
00000000: ffd8 ffe0 0010 4a46 4946 0001 ...    
     
```

The first two bytes are always `FF D8`.

### Step 3: Format the Answer

The flag is the first 2 magic bytes of JPEG in hex, separated by a space:

```bash
     
FF D8    
     
```

## Key Takeaways

This is a **Digital Forensics / File Analysis** challenge. Magic bytes are a fundamental concept in forensics — they reveal the true nature of a file regardless of its extension or name. The JPEG magic bytes `FF D8` are one of the most important file signatures to memorize. Other common ones include `50 4B` for ZIP files, `25 50 44 46` for PDF, and `4D 5A` for Windows executables (.exe).

## Flag

```bash
     
FF D8    
     
```
