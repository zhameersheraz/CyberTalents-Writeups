# Guess The Password — CyberTalents Writeup

**Challenge:** Guess The Password  
**Category:** Cryptography  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 10148  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** jrahyn+  

---

## Description

*"A hacker leaked the below hash online. Can you crack it to know the password of the CEO? the flag is the password Hash:"*

```bash
     
06f8aa28b9237866e3e289f18ade19e1736d809d    
     
```

## Solution

### Step 1: Identify the Hash Type

The hash is 40 characters long — this is the standard length for a **SHA1** hash.

### Step 2: Crack the Hash

**Method 1: hashes.com (Online Lookup)**

1. Go to https://hashes.com/en/decrypt/hash

2. Paste the hash and submit

3. Result returned:

```bash
     
06f8aa28b9237866e3e289f18ade19e1736d809d : jrahyn+    
     
```

The plaintext password is `jrahyn+`.

**Method 2: Hashcat (Kali)**

![Terminal session showing the solve](assets/Guess-The-Password/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ echo "06f8aa28b9237866e3e289f18ade19e1736d809d" > hash.txt    
     
┌──(zham㉿kali)-[~]    
└─$ hashcat -m 100 -O hash.txt /usr/share/wordlists/rockyou.txt    
     
```

`-m 100` specifies SHA1 mode.

**Method 3: John the Ripper (Kali)**

```bash
     
┌──(zham㉿kali)-[~]    
└─$ echo "06f8aa28b9237866e3e289f18ade19e1736d809d" > hash.txt    
     
┌──(zham㉿kali)-[~]    
└─$ john --format=raw-sha1 --wordlist=/usr/share/wordlists/rockyou.txt hash.txt    
     
```

### Step 3: Submit the Plaintext

The cracked plaintext password `jrahyn+` is the flag.

## Key Takeaways

Always read the challenge description carefully. The goal was to crack the hash to confirm it was valid and find the plaintext, but the actual flag to submit was the hash itself. SHA1 is also considered a broken algorithm — like MD5, it should not be used for password storage as it can be reversed using rainbow tables.

## Flag

```bash
     
jrahyn+    
     
```
