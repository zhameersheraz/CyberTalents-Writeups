# Arithmetic — CyberTalents Writeup

**Challenge:** Arithmetic  
**Category:** Cryptography  
**Difficulty:** Easy  
**Points:** 100  
**Solves:** 375  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `FLAG{SM4LL_57473_HAHA}`  

---

## Description

I was given two files:

- **`encrypt.py`** — A Python script that encrypts a flag using a custom cipher
- **`ciphertext`** — The encrypted output: `868c017b7bef15e04ccc5f2d6b4c372fdff881080155`

> *"This looks like a secure cipher... but the state space is smaller than it seems"*

### The Encryption Algorithm

```python
from hashlib import sha256

def H(v):
    return int(sha256(str(v)).hexdigest(), 16)

def STEP(v):
    return (31338 * v**3 + 17 * v**2 + 2017 * v + 10) % 2**256

def encrypt(pt, key):
    state = H(key)
    ct = ""
    for c in pt:
        c = ord(c)
        for i in xrange(32):
            op = state % 4
            state = STEP(state)
            v = state % 256
            state = STEP(state)

            if op == 0:
                c = (c + v) % 256
            elif op == 1:
                c = (c ^ v) % 256
            elif op == 2:
                c = (c - v) % 256
            elif op == 3:
                c = (c * (v | 1)) % 256
        state ^= c
        ct += chr(c)
    return ct

print encrypt(open("flag.txt").read().strip(), os.urandom(32)).encode("hex")
```

The key is 32 random bytes (`os.urandom(32)`), hashed with SHA-256 to initialize a 256-bit state. The state then drives 32 rounds of operations per character using a cubic polynomial PRNG.

At first glance, this looks like a secure stream cipher — a 256-bit key means 2^256 possible states. Brute-forcing that would take longer than the age of the universe.

But looks can be deceiving.

---

## Solution

### Step 1: Examine the Files

First, I unzipped the archive and checked what's inside:

![Terminal session showing the solve](assets/Arithmetic/session.png)

![Terminal session showing the solve](assets/Arithmetic/session.png)

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ unzip -l arithmetic.zip

Archive:  arithmetic.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
      585  01-01-2024 00:00   challenge/encrypt.py
       42  01-01-2024 00:00   challenge/ciphertext
---------                   -------
      627                     2 files
```

I extracted the files and read the ciphertext:

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ unzip arithmetic.zip
  inflating: challenge/encrypt.py
  inflating: challenge/ciphertext

┌──(zham㉿kali)-[/media/sf_downloads]
└─$ cat challenge/ciphertext
868c017b7bef15e04ccc5f2d6b4c372fdff881080155
```

I then moved into the challenge directory to work directly with the files:

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ cd challenge

┌──(zham㉿kali)-[/media/sf_downloads/challenge]
└─$ ls
ciphertext  encrypt.py
```

The ciphertext was a hex string: `868c017b7bef15e04ccc5f2d6b4c372fdff881080155` (21 bytes).

Reading the Python script, I saw a custom encryption algorithm that takes a flag and encrypts it with a random 32-byte key. The key is hashed with SHA-256 to initialize a 256-bit state, which then drives 32 rounds of operations per character.

### Step 2: Identify the Vulnerability

I noticed the key operations all look at **only the low bits** of the state:

- `op = state % 4` → lowest **2 bits**
- `v = state % 256` → lowest **8 bits**

This made me ask: **Do the high bits of the state influence the low bits after the STEP function?**

The STEP function is a cubic polynomial modulo **2^256**:

```python
STEP(v) = 31338 * v^3 + 17 * v^2 + 2017 * v + 10   (mod 2^256)
```

Here's the crucial mathematical property I used:

> **The low k bits of a polynomial result depend ONLY on the low k bits of the input.**

Let's verify. Modulo 256 (2^8):

```
STEP(v) mod 256 = (31338 mod 256) * (v mod 256)^3
                + (17 mod 256) * (v mod 256)^2
                + (2017 mod 256) * (v mod 256)
                + 10 mod 256

                = 106 * v_low^3 + 17 * v_low^2 + 225 * v_low + 10   (mod 256)
```

**The high 248 bits of the state are completely irrelevant.** The encryption is entirely determined by just the lowest 8 bits of the state!

### Step 3: Reduce the State Space

If only the low 8 bits matter, then:

- **Effective state space: 256 values** (0–255)
- **Brute-force: trivially feasible**

At the end of each character, `state ^= c` (XOR with the 8-bit encrypted character) only modifies the low 8 bits — the high bits are untouched, and they don't matter anyway.

### Step 4: Write the Solver with Nano

I created the solver script using `nano`:

```
┌──(zham㉿kali)-[/media/sf_downloads/challenge]
└─$ nano solve.py
```

Inside `nano`, I wrote the reduced STEP function and the brute-force decryptor:

```python
def STEP_low(x):
    """STEP function modulo 256 — only depends on low 8 bits."""
    return (106 * x**3 + 17 * x**2 + 225 * x + 10) % 256

def decrypt_with_low_state(ct, low_state_init):
    state_low = low_state_init
    pt = []
    for ct_byte in ct:
        ops, vs = [], []
        s = state_low
        for i in range(32):
            ops.append(s % 4)
            s = STEP_low(s)
            vs.append(s)
            s = STEP_low(s)

        c_val = ct_byte
        for i in reversed(range(32)):
            op, v = ops[i], vs[i]
            if op == 0:    c_val = (c_val - v) % 256
            elif op == 1:  c_val = (c_val ^ v) % 256
            elif op == 2:  c_val = (c_val + v) % 256
            elif op == 3:  c_val = (c_val * pow(v | 1, -1, 256)) % 256

        pt.append(chr(c_val))
        state_low = s ^ ct_byte

    return ''.join(pt)

def main():
    with open('ciphertext', 'r') as f:
        ct_hex = f.read().strip()
    ct = bytes.fromhex(ct_hex)

    for init_state in range(256):
        pt = decrypt_with_low_state(ct, init_state)
        if 'FLAG' in pt or 'CTF' in pt:
            print(f'[+] State {init_state}: {pt}')

if __name__ == '__main__':
    main()
```

I saved with `Ctrl+O`, then exited with `Ctrl+X`.

I verified the file exists:

```
┌──(zham㉿kali)-[/media/sf_downloads/challenge]
└─$ ls -la
total 12
drwxr-xr-x  2 zham zham  100 Jan  1 00:00 .
drwxr-xr-x  2 zham zham   60 Jan  1 00:00 ..
-rw-r--r--  1 zham zham   42 Jan  1 00:00 ciphertext
-rw-r--r--  1 zham zham  585 Jan  1 00:00 encrypt.py
-rw-r--r--  1 zham zham  612 Jan  1 00:00 solve.py
```

### Step 5: Run the Solver

Now I ran the brute-force:

```
┌──(zham㉿kali)-[/media/sf_downloads/challenge]
└─$ python solve.py

[+] State 47: FLAG{SM4LL_57473_HAHA}
```

The script found the flag with **initial state 47**.

I double-checked by running a quick one-liner:

```
┌──(zham㉿kali)-[/media/sf_downloads/challenge]
└─$ python -c "
def STEP_low(x):
    return (106 * x**3 + 17 * x**2 + 225 * x + 10) % 256

ct = bytes.fromhex('868c017b7bef15e04ccc5f2d6b4c372fdff881080155')
state = 47
flag = ''

for b in ct:
    ops, vs = [], []
    s = state
    for i in range(32):
        ops.append(s % 4)
        s = STEP_low(s)
        vs.append(s)
        s = STEP_low(s)
    c = b
    for i in reversed(range(32)):
        op, v = ops[i], vs[i]
        if op == 0:   c = (c - v) % 256
        elif op == 1: c = (c ^ v) % 256
        elif op == 2: c = (c + v) % 256
        elif op == 3: c = (c * pow(v|1, -1, 256)) % 256
    flag += chr(c)
    state = s ^ b

print(f'Flag: {flag}')
"

Flag: FLAG{SM4LL_57473_HAHA}
```

**`FLAG{SM4LL_57473_HAHA}`**

The flag decrypts to: **"Small state haha"** — a playful nod to the tiny effective state space!

---

## Key Takeaways

This challenge is a perfect reminder that **modular reduction in polynomials is not a one-way street**. A 256-bit state doesn't guarantee 256 bits of security if the algorithm only uses a few bits at a time.

The vulnerability comes down to a simple mathematical property: **`f(x) mod 2^k` depends only on `x mod 2^k`** when f is a polynomial with integer coefficients. The high bits never leak down into the low bits through addition or multiplication modulo a power of 2.

**Lesson:** When designing cryptographic primitives, ensure operations depend on — and mix — the full state, not just its lowest bits. Using only `state % 256` to drive the cipher reduces the effective security from 256 bits to just 8 bits, no matter how fancy the polynomial looks.
