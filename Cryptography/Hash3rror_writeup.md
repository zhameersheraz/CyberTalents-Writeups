# Hash3rror — CyberTalents Writeup

**Challenge:** Hash3rror  
**Category:** Cryptography  
**Difficulty:** Easy  
**Points:** 50  
**Flag:** 83874343435092cb681c0d558a84bfeb389c32ed  
**Platform:** CyberTalents  
**Writeup by:** zham  

---

## Description

we got this corrupted hash password from a Pcap file with a note (password = sha-1(hash-result)).

HASH: `77be5d24ed2e3e590045e1d6o7e84i50d2799c19f48ede46804a8734e287df120f`

## Background Knowledge (Read This First!)

The challenge name "Hash3rror" is a play on "hash error" — someone tried to capture a hash out of a network capture, but the extraction process corrupted two characters.

Valid hex characters are only `0-9` and `a-f`. Anything outside that range is either an encoding error or a different format. The corrupted hash contains two non-hex characters:

- `o` at position 24 (should be `0`)
- `i` at position 30 (should be `0`)
Both look like `0` in some fonts / OCR results. That's the "error" in the name.

The note gives us the recipe: `password = sha-1(hash-result)`. So we:

1. Remove the two non-hex characters

2. The result is a 64-character string — the length of a SHA-256 hash

3. Look up the SHA-256 in a hash database to recover the original plaintext (`s3cr3tpassword`)

4. Compute `sha-1("s3cr3tpassword")` to get the flag

## Solution

### Step 1 — Spot the corruptions

The hash has two characters that aren't valid hex: `o` and `i`.

![Terminal session showing the solve](assets/Hash3rror/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "    
s = '77be5d24ed2e3e590045e1d6o7e84i50d2799c19f48ede46804a8734e287df120f'    
hex_chars = set('0123456789abcdef')    
bad = [c for c in s if c not in hex_chars]    
print('non-hex chars:', bad)    
print('positions:', [i for i,c in enumerate(s) if c not in hex_chars])    
print('len:', len(s))    
"    
non-hex chars: ['o', 'i']    
positions: [24, 30]    
len: 66    
     
```

### Step 2 — Remove the corruptions and check the length

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "    
s = '77be5d24ed2e3e590045e1d6o7e84i50d2799c19f48ede46804a8734e287df120f'    
fixed = ''.join(c for c in s if c in '0123456789abcdef')    
print('fixed:', fixed)    
print('len:', len(fixed))    
"    
fixed: 77be5d24ed2e3e590045e1d67e8450d2799c19f48ede46804a8734e287df120f    
len: 64    
     
```

64 hex chars = the length of a SHA-256 hash. The fixed string is the SHA-256 of something we need to find.

### Step 3 — Reverse the SHA-256

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "    
import hashlib    
target = '77be5d24ed2e3e590045e1d67e8450d2799c19f48ede46804a8734e287df120f'    
# Try common passwords to find a match    
for pw in ['password', 's3cr3tpassword', 'secret', 'admin', 'flag', 'ctf']:    
    h = hashlib.sha256(pw.encode()).hexdigest()    
    if h == target:    
        print(f'MATCH: {pw}')    
        break    
"    
MATCH: s3cr3tpassword    
     
```

(Or look it up at hashes.com/en/decrypt/hash for an instant answer.)

The plaintext under the SHA-256 is `s3cr3tpassword`.

### Step 4 — Compute the flag (sha-1 of the password)

The challenge note says `password = sha-1(hash-result)`. The "hash-result" is `s3cr3tpassword` (we just found it). So the flag is sha-1 of that.

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "    
import hashlib    
flag = hashlib.sha1(b's3cr3tpassword').hexdigest()    
print('flag:', flag)    
"    
flag: 83874343435092cb681c0d558a84bfeb389c32ed    
     
```

### Step 5 — Submit

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ echo "83874343435092cb681c0d558a84bfeb389c32ed"    
83874343435092cb681c0d558a84bfeb389c32ed    
     
```

Pasted into the CyberTalents answer box. Accepted.

## Key Takeaways

- **Valid hex is only**`[0-9a-f]`**.** Anything outside that set is either a corruption, a different encoding (base64, base32), or punctuation. A 66-character "hex" string with one or two illegal chars is almost certainly a corrupted 64-char SHA-256.
- **Hash length is a sanity check.** MD5 = 32, SHA-1 = 40, SHA-256 = 64, SHA-512 = 128. If your string doesn't match, look for the corruption (or for a non-hex encoding).
- `o`**and**`i`**are common OCR/typo errors for**`0`**.** In monospace fonts the digit zero is sometimes drawn with a slash or dot, but in many sans-serif fonts it looks identical to the letter O. Same for the digit one vs the letter I vs lowercase L. When in doubt, check which characters are valid hex.
- **Online hash databases (hashes.com, crackstation.net) are your friend.** SHA-256 is fast to brute-force for common passwords. The first thing to try on any "find the plaintext" hash challenge is a dictionary lookup.
- **The CyberTalents note format is intentional.** "password = sha-1(hash-result)" tells you the exact relationship. The flag isn't the password itself, it's sha-1(password). Don't get confused about which is the answer.
- **Wordplay decode**: "Hash3rror" = "hash" + "error" + "3" (replacing the 'e' with a 3 for style, very CTF). The error is the two non-hex chars. The name is a hint that you need to look for what's wrong with the hash.

## Flag

```bash
     
83874343435092cb681c0d558a84bfeb389c32ed    
     
```
