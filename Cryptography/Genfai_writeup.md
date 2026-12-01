# Genfei — CyberTalents Writeup

**Challenge:** Genfei  
**Category:** Cryptography  
**Difficulty:** Medium  
**Points:** 100  
**Solves:** 1038  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** FLAG{G3N3R4L123D_F31573L_EZ!}  

---

## Description

*"We found an encrypted secret and an encrypting machine. It seems to be a complicated**cipher,**can you break it?"*

## Solution

### Step 1: Extract the ZIP

![Terminal session showing the solve](assets/Genfei/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ unzip genfei.zip    
Archive:  genfei.zip    
  inflating: challenge/encrypt.py    
  inflating: challenge/flag.enc    
     
```

### Step 2: Read the Encryption Script

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cat challenge/encrypt.py    
     
```

```bash
     
import sys    
from struct import pack, unpack    
     
def F(w):    
    return ((w * 31337) ^ (w * 1337 >> 16)) % 2**32    
     
def encrypt(block):    
    a, b, c, d = unpack("<4I", block)    
    for rno in xrange(32):    
        a, b, c, d = b ^ F(a | F(c ^ F(d)) ^ F(a | c) ^ d), c ^ F(a ^ F(d) ^ (a | d)), d ^ F(a | F(a) ^ a), a ^ 31337    
        a, b, c, d = c ^ F(d | F(b ^ F(a)) ^ F(d | b) ^ a), b ^ F(d ^ F(a) ^ (d | a)), a ^ F(d | F(d) ^ d), d ^ 1337    
    return pack("<4I", a, b, c, d)    
     
pt = open(sys.argv[1]).read()    
while len(pt) % 16: pt += "#"    
     
ct = "".join(encrypt(pt[i:i+16]) for i in xrange(0, len(pt), 16))    
open(sys.argv[1] + ".enc", "w").write(ct)    
     
```

Key observations:

- The cipher operates on **16-byte blocks** split into 4 unsigned 32-bit integers
- It runs **32 rounds**, each with **2 half-rounds**
- There is **no key** — entirely deterministic
- All operations are **XOR and arithmetic**, which are reversible
### Step 3: Write the Decryption Script

Since there is no key, decryption means running each round backwards. We create `decrypt.py`:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ nano decrypt.py    
     
```

```bash
     
from struct import pack, unpack    
     
def F(w):    
    return ((w * 31337) ^ (w * 1337 >> 16)) % 2**32    
     
def decrypt(block):    
    a, b, c, d = unpack("<4I", block)    
    for rno in range(32):    
        # Reverse second half-round    
        d_old = d ^ 1337    
        a_old = c ^ F(d_old | F(d_old) ^ d_old)    
        b_old = b ^ F(d_old ^ F(a_old) ^ (d_old | a_old))    
        c_old = a ^ F(d_old | F(b_old ^ F(a_old)) ^ F(d_old | b_old) ^ a_old)    
        a, b, c, d = a_old, b_old, c_old, d_old    
     
        # Reverse first half-round    
        a_old = d ^ 31337    
        d_old = c ^ F(a_old | F(a_old) ^ a_old)    
        c_old = b ^ F(a_old ^ F(d_old) ^ (a_old | d_old))    
        b_old = a ^ F(a_old | F(c_old ^ F(d_old)) ^ F(a_old | c_old) ^ d_old)    
        a, b, c, d = a_old, b_old, c_old, d_old    
    return pack("<4I", a, b, c, d)    
     
ct = open("challenge/flag.enc", "rb").read()    
pt = b""    
for i in range(0, len(ct), 16):    
    pt += decrypt(ct[i:i+16])    
     
print(pt.rstrip(b'#').decode())    
     
```

### Step 4: Run the Script

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 decrypt.py    
FLAG{G3N3R4L123D_F31573L_EZ!}    
     
```

## Key Takeaways

This challenge demonstrates why **keyless ciphers** are not real encryption. Without a secret key, any cipher can be reversed by analyzing the algorithm. The XOR operations are inherently reversible — working backwards through each round recovers the original plaintext.

## Files

- `encrypt.py` — the encryption script
- `flag.enc` — the encrypted flag

## Flag

```bash
     
FLAG{G3N3R4L123D_F31573L_EZ!}    
     
```
