# Transposed — CyberTalents Writeup

**Challenge:** Transposed  
**Category:** Cryptography  
**Difficulty:** Medium  
**Points:** 100  
**Solves:** 475  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** FLAG{##CL4SS1CAL_CRYPTO_TRANSPOS1T1ON##}  

---

## Description

*"**sseemga* *si* *dsenarotps**?"*

The description itself is a clue — it's a transposed message. Rearranging it reveals: **"message is transposed?"**

**FLAG Format:** `FLAG{``flagbody``}`

## Solution

### Step 1: Set Up the Environment

![Terminal session showing the solve](assets/Transposed/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ unzip transposed.zip && cd challenge && ls    
encrypt.py  output    
     
```

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads/challenge]    
└─$ cat output    
L{NTP#AGLCSF.#OAR4A#STOL11__}PYCCTO1N#RS.S    
     
```

### Step 2: Understand the Inverse Operations

To decrypt, we reverse all four steps **in reverse order** for all 100 rounds:

| Reverse Step | Operation | How to Invert |
|---|---|---|
| 4 | Inverse column permutation | Apply the inverse of perm to each chunk |
| 3 | Rotate right by 1 | msg[-1:] + msg[:-1] |
| 2 | Inverse even/odd split | Interleave the two halves back together |
| 1 | Rotate right by 1 | msg[-1:] + msg[:-1] |

**Inverse of even/odd split** — if `split(s) =``s[``0::2] + s[1::2]`, then to undo it:

```bash
     
def inv_even_odd_split(s):    
    n = len(s)    
    half = n // 2    
    result = [''] * n    
    for i in range(half):    
        result[2*i] = s[i]        # even positions ← first half    
        result[2*i+1] = s[half+i] # odd positions  ← second half    
    return ''.join(result)    
     
```

### Step 3: Write the Solver — Brute Force All Permutations

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads/challenge]    
└─$ nano solve.py    
     
```

```bash
     
from itertools import permutations    
     
W = 7    
ciphertext = "L{NTP#AGLCSF.#OAR4A#STOL11__}PYCCTO1N#RS.S"    
     
def rotate_right(s, n=1):    
    return s[-n:] + s[:-n]    
     
def inv_even_odd_split(s):    
    n = len(s)    
    half = n // 2    
    result = [''] * n    
    for i in range(half):    
        result[2*i] = s[i]    
        result[2*i+1] = s[half+i]    
    return ''.join(result)    
     
def inv_permute_cols(msg, perm):    
    inv = [0] * W    
    for i, p in enumerate(perm):    
        inv[p] = i    
    res = ""    
    for j in range(0, len(msg), W):    
        chunk = msg[j:j+W]    
        new_chunk = [''] * W    
        for k in range(W):    
            new_chunk[inv[k]] = chunk[k]    
        res += ''.join(new_chunk)    
    return res    
     
def decrypt(ciphertext, perm):    
    msg = ciphertext    
    for i in range(100):    
        msg = inv_permute_cols(msg, perm)   # Undo step 4    
        msg = rotate_right(msg, 1)           # Undo step 3    
        msg = inv_even_odd_split(msg)        # Undo step 2    
        msg = rotate_right(msg, 1)           # Undo step 1    
    return msg    
     
# Brute-force all 7! = 5040 permutations    
for perm in permutations(range(W)):    
    result = decrypt(ciphertext, list(perm))    
    if 'flag' in result.lower() or '{' in result and '}' in result:    
        print(f"perm={perm}  =>  {result}")    
     
```

### Step 4: Run the Solver

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads/challenge]    
└─$ python3 solve.py    
perm=(1, 2, 3, 5, 4, 6, 0)  =>  CTF1}1ALS..YSCP#NT1LNROL_SSO_4O#AC#RPAG{T#    
perm=(3, 4, 5, 6, 1, 0, 2)  =>  CTFTLRPNA_SO_S4#{OPSOSG##C1A}LY1T#LRN.A1.C    
perm=(4, 6, 1, 0, 5, 2, 3)  =>  FLAG{##CL4SS1CAL_CRYPTO_TRANSPOS1T1ON##}..    
     
```

Three candidates appear, but only one produces a clean, readable flag — the third result with permutation `(4, 6, 1, 0, 5, 2, 3)`.

## Key Takeaways

This challenge is a classic **columnar transposition cipher** applied repeatedly — hence the name *"Transposed"*. The vulnerability lies in the **unknown but small****keyspace**: with W=7, there are only 5040 possible permutations, making brute-force trivial.

The core lesson: **a small key space is no key space**. Even a complex multi-round cipher is breakable if the number of possible keys is small enough to enumerate. Always ensure your key space is cryptographically large (e.g., 128+ bits).

## Challenge Files

The challenge provides a ZIP containing two files:

```bash
     
challenge/    
├── encrypt.py    ← the encryption script    
└── output        ← the encrypted ciphertext    
     
```

**output:**

```bash
     
L{NTP#AGLCSF.#OAR4A#STOL11__}PYCCTO1N#RS.S    
     
```

## Understanding the Encryption

Reading `encrypt.py` carefully:

```bash
     
import random    
     
W = 7    
perm = range(W)    
random.shuffle(perm)    
     
msg = open("flag.txt").read().strip()    
while len(msg) % (2*W):    
    msg += "."    
     
for i in xrange(100):    
    msg = msg[1:] + msg[:1]       # Step 1: rotate left by 1    
    msg = msg[0::2] + msg[1::2]   # Step 2: even/odd split    
    msg = msg[1:] + msg[:1]       # Step 3: rotate left by 1    
    res = ""    
    for j in xrange(0, len(msg), W):    
        for k in xrange(W):    
            res += msg[j:j+W][perm[k]]    
    msg = res                      # Step 4: column permutation    
print msg    
     
```

Each of the **100 rounds** applies four operations:

| Step | Operation | Description |
|---|---|---|
| 1 | msg[1:] + msg[:1] | Rotate the string left by 1 |
| 2 | msg[0::2] + msg[1::2] | Split even-indexed chars first, then odd |
| 3 | msg[1:] + msg[:1] | Rotate left by 1 again |
| 4 | Column permutation | Shuffle each block of W=7 using a secret perm |

The **key weakness**: `perm` is randomly generated and not saved — but since W=7, there are only **7! = 5040** possible permutations. We can brute-force all of them.

## Flag

```bash
     
FLAG{##CL4SS1CAL_CRYPTO_TRANSPOS1T1ON##}    
     
```
