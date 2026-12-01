# Pressure — CyberTalents Writeup

**Challenge:** Pressure  
**Category:** Cryptography  
**Difficulty:** Medium  
**Points:** 100  
**Solves:** 224  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** FLAG{COMPRESSION_IS_NOOOOOOOT_ENCRYPTION}  

---

## Description

*"High-pressure encryption! Break it!"*

The word **"pressure"** is the key hint — in physics and engineering, pressure is related to compression. This challenge is telling us exactly what it is.

**FLAG Format:** `FLAG{flagbody}`

## Solution

### Step 1: Download and Inspect the File

![Terminal session showing the solve](assets/Pressure/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ file output    
output: data    
     
```

`file` can't identify it directly, so let's dump the raw bytes.

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ od -A x -t x1z output    
000000 21 21 21 45 4e 43 52 59 50 54 49 4f 4e 21 21 21  >!!!ENCRYPTION!!!<    
000010 78 9c 73 f3 71 74 af 76 f6 f7 0d 08 72 0d 0e f6  >x.s.qt.v....r...<    
000020 f4 f7 8b f7 0c 8e f7 f3 87 80 90 78 57 3f e7 a0  >...........xW?..<    
000030 c8 80 10 a0 78 2d 00 0b e2 0c f4                 >....x-.....<    
     
```

Two things immediately stand out:

| Offset | Bytes | Meaning |
|---|---|---|
| 0x00 | 21 21 21 45 4e 43 52 59 50 54 49 4f 4e 21 21 21 | ASCII: !!!ENCRYPTION!!! — a fake header |
| 0x10 | 78 9c | zlib magic bytes — this is compressed data, not encrypted! |

The `78 9c` signature is the well-known zlib deflate header. There is **zero actual encryption** — the data is simply zlib-compressed with a misleading label slapped on top.

### Step 2: Identify the Magic Bytes

`78 9c` is the zlib deflate magic:

| Bytes | Format |
|---|---|
| 78 01 | zlib — low compression |
| 78 9C | zlib — default compression ✅ |
| 78 DA | zlib — best compression |

This is a well-known signature you should memorize for CTFs.

### Step 3: Strip the Header and Decompress

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 solve.py    
     
```

```bash
     
import zlib    
     
with open("output", "rb") as f:    
    data = f.read()    
     
# Skip the fake 16-byte "!!!ENCRYPTION!!!" header    
compressed = data[16:]    
     
# Decompress with zlib    
flag = zlib.decompress(compressed)    
print(flag.decode())    
     
```

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 solve.py    
FLAG{COMPRESSION_IS_NOOOOOOOT_ENCRYPTION}    
     
```

## Key Takeaways

The challenge name **"Pressure"** was a direct hint — compression = pressure. The file was never encrypted; it was just zlib-compressed with a fake `!!!ENCRYPTION!!!` header to mislead solvers.

The flag itself delivers the lesson: **Compres****sion is NOT encryption.** Zlib reduces file size but provides zero confidentiality — anyone with `zlib.decompress()` can recover the original data instantly. Always use proper encryption (AES, ChaCha20, etc.) when data confidentiality is required.

**CTF tip:** Always check the magic bytes of unknown files. `78 9C` = zlib, `1F 8B` = gzip, `42 5A` = bzip2 — these are your best friends in crypto and forensics challenges.

## Challenge File

The challenge provides a single binary file called `output` with no extension.

## Flag

```bash
     
FLAG{COMPRESSION_IS_NOOOOOOOT_ENCRYPTION}    
     
```
