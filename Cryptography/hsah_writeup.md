# hsah — CyberTalents Writeup

**Challenge:** hsah  
**Category:** Cryptography  
**Difficulty:** Medium  
**Points:** 100  
**Solves:** 415  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** FLAG{Find-the-hash-in-trash!!}  

---

## Description

*"**Unhash**the trash?"*

The challenge name **hsah** is **hash** spelled backwards — fitting, since the encryption reverses hash fragments and buries them in random trash bytes.

**FLAG Format:** `FLAG{``flagbody``}`

## Solution

### Step 1: Inspect the Output

![Terminal session showing the solve](assets/hsah/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cat output    
a9693c8ab3579771199c6232692abf50938331b72fe84de8fcb07f989573f4be...    
     
```

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "print(len(open('output').read().strip()))"    
2580    
     
```

The output is one long hex string blending real hash fragments with random noise.

### Step 2: Identify the Key Vulnerability

SHA512 is **deterministic** — `sha512("FL")` always produces the same 128-char hex string. Even with random slicing `[a:-b]`, the reversed fragment is always a **substring** of `sha512(pair)``[::``-1]`.

The critical constraint:

```bash
     
sha512(pair)[a:-b][::-1]  ==  sha512(pair)[::-1][b : 128-a]    
     
```

So every hash fragment in the output is a substring of some `sha512(pair)``[::``-1]`, **starting at index b where b ∈ [1, 16]**. This tiny valid range is what makes brute-force feasible.

The minimum fragment length is `128 - 16 - 16 = 96` hex chars — long enough to be unique across all pairs.

### Step 3: Precompute All Pair Hashes

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 solve.py    
     
```

```bash
     
import hashlib    
import string    
     
chars = string.printable  # all printable ASCII characters    
hashes = {}    
     
for c1 in chars:    
    for c2 in chars:    
        pair = c1 + c2    
        # Store the REVERSED full sha512 for each pair    
        hashes[pair] = hashlib.sha512(pair.encode()).hexdigest()[::-1]    
     
print(f"Precomputed {len(hashes)} pairs")  # 10000 pairs    
     
```

### Step 4: Slide a 96-char Window Across the Output

For each position in the output, take a 96-char window and check if it appears at index `b ∈ [1,16]` inside any pair's reversed sha512. If yes — that's a valid hash fragment match.

```bash
     
output = open("output").read().strip()    
     
pair_positions = {}    
     
for pos in range(len(output) - 96 + 1):    
    window = output[pos:pos+96]    
    for pair, rev_hash in hashes.items():    
        idx = rev_hash.find(window)    
        if idx != -1 and 1 <= idx <= 16:   # b must be 1..16    
            if pair not in pair_positions:    
                pair_positions[pair] = []    
            pair_positions[pair].append(pos)    
     
```

### Step 5: Order Matches and Reconstruct the Flag

Each pair appears at a range of positions (due to variable-length random prefixes). Using the **earliest** position for each pair and sorting gives the correct order:

```bash
     
# Earliest position per pair    
pair_min_pos = {pair: min(positions) for pair, positions in pair_positions.items()}    
     
# Sort by position → flag order    
ordered = sorted(pair_min_pos.items(), key=lambda x: x[1])    
     
flag = ''.join([pair for pair, pos in ordered])    
print(flag)    
     
```

**Output:**

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 solve.py    
Precomputed 10000 pairs    
     
Pairs in order of appearance:    
  pos=  44: 'FL'    
  pos= 271: 'AG'    
  pos= 473: '{F'    
  pos= 612: 'in'    
  pos= 797: 'd-'    
  pos= 946: 'th'    
  pos=1084: 'e-'    
  pos=1234: 'ha'    
  pos=1395: 'sh'    
  pos=1561: '-i'    
  pos=1716: 'n-'    
  pos=1893: 'tr'    
  pos=2124: 'as'    
  pos=2288: 'h!'    
  pos=2452: '!}'    
     
Flag: FLAG{Find-the-hash-in-trash!!}    
     
```

### How the Attack Works (Visual)

```bash
     
Output: [trash][  FL hash fragment  ][trash][  AG hash fragment  ][trash]...    
                    ↑ pos=44                     ↑ pos=271    
     
sha512("FL")[::-1]: ....[fragment starts at b=8]....    
                             matches! b ∈ [1,16] ✓    
     
```

The random trash is indistinguishable from real hex — but the 96-char minimum fragment length and the `b ∈ [1,16]` constraint make false positives essentially impossible.

## Key Takeaways

This challenge shows that **hashing is not encryption**. SHA512 is a one-way function designed for integrity, not confidentiality — since it's deterministic, any fragment of a short input's hash can be matched by simply recomputing the hash for all candidates.

Two design flaws made it breakable:

**Short inputs:** Each pair is only 2 characters, giving at most 10,000 candidates — trivially enumerable.

**Fragment uniqueness:** A 96-char substring of a sha512 hash is unique enough to identify its input with certainty, even when sliced and reversed.

**CTF tip:** Whenever you see hashing of small/short values (single chars, pairs, words), brute-force is almost always the intended path. Hashing ≠ encrypting.

## Challenge Files

The ZIP contains two files:

```bash
     
challenge/    
├── encrypt.py    ← the encryption script    
└── output        ← the encrypted output    
     
```

**encrypt.py:**

```bash
     
import os    
import hashlib    
import random    
     
msg = open("flag.txt").read().strip()    
     
res = ""    
for i in xrange(0, len(msg), 2):    
    pair = msg[i:i+2]    
    a = random.randint(1, 16)    
    b = random.randint(1, 16)    
    res += os.urandom(random.randint(0, 31)).encode("hex")    
    res += hashlib.sha512(pair).hexdigest()[a:-b][::-1]    
    res += os.urandom(random.randint(0, 31)).encode("hex")    
print res    
     
```

## Understanding the Encryption

The flag is split into **2-character pairs**. Each pair is processed as follows:

```bash
     
[0–62 random hex chars] + sha512(pair)[a:-b][::-1] + [0–62 random hex chars]    
     
```

Where `a` and `b` are random integers from **1 to 16**.

| Component | Size (hex chars) | Content |
|---|---|---|
| Random prefix | 0 – 62 | os.urandom(0..31) encoded as hex — pure noise |
| Hash fragment | 96 – 126 | sha512(pair)[a:-b][::-1] — reversed hash slice |
| Random suffix | 0 – 62 | os.urandom(0..31) encoded as hex — pure noise |

The total output is **2580 hex characters**, meaning the flag has roughly **15 two-character pairs** → ~30 characters.

## Flag

```bash
     
FLAG{Find-the-hash-in-trash!!}    
     
```
