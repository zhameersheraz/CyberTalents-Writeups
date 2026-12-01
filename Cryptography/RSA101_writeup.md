# RSA101 — CyberTalents Writeup

**Challenge:** RSA101  
**Category:** Cryptography  
**Difficulty:** Basic (Easy)  
**Points:** 25  
**Flag:** flag{RSA_nice_try}  
**Platform:** CyberTalents  
**Writeup by:** zham  

---

## Description

we received a message from our agent but we don't know how to use our key to read the message

## Background Knowledge (Read This First!)

This is the most basic RSA decryption challenge. The setup:

- Someone encrypted a message with an RSA public key
- We have the matching private key
- Decrypt with the private key to get the plaintext
The challenge name "RSA101" tells you it's an intro-level RSA challenge. The hint "we don't know how to use our key" is a tongue-in-cheek way of saying "just use openssl or PyCryptodome".

The cipher is 128 bytes = 1024 bits, which exactly matches the key size (1024-bit RSA). This is consistent with **PKCS#1 v1.5** padding, which is the default for `openssl rs``autl -encrypt`. PKCS#1 v1.5 prepends 11+ bytes of padding to the plaintext, so the max plaintext is `128 - 11 = 117 bytes`. The other common padding is **OAEP**, which is more modern and secure.

## Solution

### Step 1 — Inspect the files

![Terminal session showing the solve](assets/RSA101/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ ls rsa101/    
cipher  key.pem    
     
```

The `key.pem` is a standard PKCS#1 private key. The `cipher` is 128 bytes of binary.

### Step 2 — Decrypt with PyCryptodome

![The flag in the terminal output](assets/RSA101/flag.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "    
from Crypto.PublicKey import RSA    
from Crypto.Cipher import PKCS1_v1_5, PKCS1_OAEP    
     
with open('rsa101/key.pem', 'rb') as f:    
    key = RSA.import_key(f.read())    
print(f'key size: {key.size_in_bits()} bits')    
     
with open('rsa101/cipher', 'rb') as f:    
    ct = f.read()    
     
# Try PKCS#1 v1.5 first (this is what openssl rsault uses)    
try:    
    pt = PKCS1_v1_5.new(key).decrypt(ct, sentinel=None)    
    print(f'PKCS1_v1_5: {pt}')    
except Exception as e:    
    print(f'PKCS1_v1_5 failed: {e}')    
     
# Try OAEP    
try:    
    pt = PKCS1_OAEP.new(key).decrypt(ct)    
    print(f'OAEP: {pt}')    
except Exception as e:    
    print(f'OAEP failed: {e}')    
"    
key size: 1024 bits    
PKCS1_v1_5: b'flag{RSA_nice_try}\n'    
     
```

### Step 3 — Submit

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ echo "flag{RSA_nice_try}"    
flag{RSA_nice_try}    
     
```

Pasted into the CyberTalents answer box. Accepted.

## Key Takeaways

- **Standard RSA decryption is a 3-line Python script** with PyCryptodome. The hard parts of RSA are key generation, padding schemes, and side-channel attacks — not the actual decrypt operation.
- **Try PKCS#1 v1.5 first, then OAEP.** Most CTF challenges use `openssl r``sautl -encrypt` which defaults to PKCS#1 v1.5. OAEP is more modern and used in newer protocols (TLS 1.3, PGP, etc.).
- `openssl rsautl -decrypt -inkey key.pem -in cipher`**is the CLI equivalent** if you don't want to write Python. Same result.
- **Wordplay decode**: "RSA101" = "RSA" + "101" (a 101-level intro course). The name literally says "intro to RSA". And the flag "RSA_nice_try" plays on the "nice try" pun — RSA is the encryption, and you just decrypted it.
- **The "we don't know how to use our key" line is a meme.** It's a poke at the fact that so many beginners get stuck on the "what do I do with this PEM file" step when the answer is literally `from Crypto.PublicKey import RSA; RSA.import_key(open('key.pem','rb').read())`.

## Files

- `key.pem` — 1024-bit RSA private key (PEM format)
- `cipher` — 128 bytes of encrypted data

## Flag

```bash
     
flag{RSA_nice_try}    
     
```
