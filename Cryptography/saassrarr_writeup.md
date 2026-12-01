# saassrarr — CyberTalents Writeup

**Challenge:** saassrarr  
**Category:** Cryptography  
**Difficulty:** Medium  
**Points:** 100  
**Solves:** 266  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** FLAG{TRRRIPLE_PR!M3_RRRSSSAA}  

---

## Description

*"Triple power encryption!"*

The challenge name **saassrarr** is an anagram — rearrange the letters and you get **RSA RSA RSA**. Triple power, triple RSA.

**FLAG Format:** `FLAG{flagbody}`

## Solution

### Step 1: Inspect the Parameters

![Terminal session showing the solve](assets/saassrarr/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "    
N = 29376184821108156618286183148714771792276652929137914081529218159551556583417    
print('Bit length:', N.bit_length())    
"    
Bit length: 255    
     
```

N is only **255 bits** — far too small for real RSA (2048+ bits). This signals it can be factored.

### Step 2: Factor N

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "    
from sympy import factorint    
N = 29376184821108156618286183148714771792276652929137914081529218159551556583417    
print(factorint(N))    
"    
     
```

```bash
     
{    
  12560041438154300011: 1,    
  6980725708436535193: 1,    
  335045466549163140819709404768107130979: 1    
}    
     
```

N has **three prime factors**:

| Factor | Value |
|---|---|
| p1 | 12560041438154300011 |
| p2 | 6980725708436535193 |
| p3 | 335045466549163140819709404768107130979 |

With all three factors known, we can compute Euler's totient:

```bash
     
phi(N) = (p1 - 1) × (p2 - 1) × (p3 - 1)    
     
```

### Step 3: Decrypt All Three Layers

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 solve.py    
     
```

```bash
     
from sympy import mod_inverse    
     
N = 29376184821108156618286183148714771792276652929137914081529218159551556583417    
E = (31337, 313337, 3133337)    
C = 25141551253203903049478219501897633456478106882428713823304640429548556653914    
     
# Step 1: Factor N    
p1 = 12560041438154300011    
p2 = 6980725708436535193    
p3 = 335045466549163140819709404768107130979    
     
# Step 2: Compute phi(N)    
phi = (p1 - 1) * (p2 - 1) * (p3 - 1)    
     
# Step 3: Reverse layer 3 → recover C2    
d3 = mod_inverse(E[2], phi)    
C2 = (pow(C, d3, N) - 1) % N    
     
# Step 4: Reverse layer 2 → recover C1    
d2 = mod_inverse(E[1], phi)    
C1 = (pow(C2, d2, N) - 1) % N    
     
# Step 5: Reverse layer 1 → recover M    
d1 = mod_inverse(E[0], phi)    
M  = pow(C1, d1, N)    
     
# Step 6: Convert integer back to ASCII    
flag = bytes.fromhex(hex(M)[2:]).decode()    
print(flag)    
     
```

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 solve.py    
FLAG{TRRRIPLE_PR!M3_RRRSSSAA}    
     
```

### Decryption Flow

```bash
     
C  ──[d3]──▶  C2+1  ──[-1]──▶  C2    
C2 ──[d2]──▶  C1+1  ──[-1]──▶  C1    
C1 ──[d1]──▶  M    
M  ──[hex→bytes]──▶  FLAG{...}    
     
```

## Key Takeaways

This challenge stacks **three RSA encryptions** on the same weak modulus N. Two critical mistakes made it trivially breakable:

**Weak modulus (255 bits):** Real RSA requires at least 2048-bit moduli. A 255-bit N can be factored in seconds with modern tools — once you have the factors, phi(N) is known, and every private key `d` can be computed instantly.

**Reusing N across all layers:** Even if the exponents differ, sharing the same N means a single factorization breaks all three layers simultaneously. Triple encryption with a broken key gives you zero additional security.

**CTF tip:** Whenever you see RSA with a small N (under ~512 bits), always try `sympy.factorint()` or factordb.com first — it's usually the intended path.

## Challenge Files

The ZIP contains two files:

```bash
     
challenge/    
├── encrypt.py    ← the encryption script    
└── ciphertext    ← the encrypted output    
     
```

**encrypt.py:**

```bash
     
N = 29376184821108156618286183148714771792276652929137914081529218159551556583417    
E = 31337, 313337, 3133337    
     
M = int(open("flag.txt").read().strip().encode("hex"), 16)    
print pow(pow(pow(M, E[0], N)+1, E[1], N)+1, E[2], N)    
     
```

**ciphertext:**

```bash
     
25141551253203903049478219501897633456478106882428713823304640429548556653914    
     
```

## Understanding the Encryption

The flag `M` is encrypted in **three nested RSA-like layers** using the same modulus `N` but three different public exponents:

```bash
     
C1 = pow(M,    E[0], N)        →  first  RSA layer    
C2 = pow(C1+1, E[1], N)        →  second RSA layer  (+1 between layers)    
C  = pow(C2+1, E[2], N)        →  third  RSA layer  (+1 between layers)    
     
```

To decrypt we need to **peel back each layer in reverse**, which requires computing the modular inverse of each exponent — and for that we need `phi(N)`, which requires **factoring N**.

## Flag

```bash
     
FLAG{TRRRIPLE_PR!M3_RRRSSSAA}    
     
```
