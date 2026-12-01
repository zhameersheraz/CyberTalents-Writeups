# Red Stone Admin — CyberTalents Writeup

**Challenge:** Red Stone Admin  
**Category:** Cryptography  
**Difficulty:** Hard  
**Points:** 200  
**Solves:** 313  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** 3133333333333333333337  

---

## Description

*"This code was run on a**megacomputer**but we lost our secret. Can you find it?"*

## Solution

### Step 1: Read the File

![Terminal session showing the solve](assets/Red-Stone-Admin/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cat timewise.hs    
     
```

```bash
     
-- $ runhaskell magic.hs    
-- Output: 35979253760252124533044326983738660434153    
     
module Main where    
     
n = 0x10000000000000000000000000000000055    
     
secret = 0 -- forgotten, find it!    
     
a x 0 = x    
a x c = a (x + 1 - (x + 1) `div` n * n) (c - 1)    
     
m x 0 = 0    
m x 1 = x    
m x c = a x (m x (c - 1))    
     
e x 0 = 1    
e x 1 = x    
e x c = m x (e x (c - 1))    
     
main = print $ e secret 31337    
     
```

### Step 2: Understand the Math

Breaking down each function:

- `a x c` → adds 1 to x, c times, mod n → `(x + c) mod n`
- `m x c` → adds x to itself, c times, mod n → `(x * c) mod n`
- `e x c` → multiplies x by itself, c times, mod n → `x^c``mod n`
So `main = print $ e secret 31337` computes:

```bash
     
secret^31337 mod n = 35979253760252124533044326983738660434153    
     
```

We need to find `secret` given the output.

### Step 3: Check if n is Prime

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "from sympy import isprime; n=0x10000000000000000000000000000000055; print(isprime(n))"    
True    
     
```

Since `n` is prime, this is essentially an **RSA decryption** problem. Because `n` is prime:

```bash
     
φ(n) = n - 1    
     
```

### Step 4: Write the Solver

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ nano solve.py    
     
```

```bash
     
from sympy import mod_inverse    
     
n      = 0x10000000000000000000000000000000055    
target = 35979253760252124533044326983738660434153    
exp    = 31337    
     
# Since n is prime, phi(n) = n - 1    
phi_n = n - 1    
     
# Find modular inverse of exponent    
# secret^exp ≡ target (mod n)    
# → secret = target^(exp^-1 mod phi(n)) mod n    
d = mod_inverse(exp, phi_n)    
secret = pow(target, d, n)    
     
print(f"secret = {secret}")    
     
```

### Step 5: Run and Get the Flag

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 solve.py    
secret = 3133333333333333333337    
     
```

Verify it:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "    
n=0x10000000000000000000000000000000055    
print(pow(3133333333333333333337, 31337, n))    
"    
35979253760252124533044326983738660434153    
     
```

Output matches the expected value — correct!

## Key Takeaways

This challenge is essentially **RSA decryption without padding**. The modulus `n` is prime, making `φ(n) = n - 1`. The exponent `31337` has a modular inverse over `φ(n)`, which acts as the decryption key. Using `secret =``target^d``mod n` where `d = 31337^-1 mod φ(n)` recovers the original secret.

## Files

- `timewise.hs` — a Haskell program

## Flag

```bash
     
3133333333333333333337    
     
```
