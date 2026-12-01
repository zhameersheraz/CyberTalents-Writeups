# Crack the Hash — CyberTalents Writeup

**Challenge:** Crack the Hash  
**Category:** Cryptography  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 11281  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** Iamtheflag  

---

## Description

*"A hacker leaked the below hash online. Can you crack it to know the password of the CEO?"*

```bash
     
1ab566b9fa5c0297295743e7c2a6ec27    
     
```

## Solution

### Step 1: Identify the Hash Type

The hash is 32 characters long — this is the standard length for an **MD5** hash.

### Step 2: Crack the Hash

**Method 1: hashes.com (Online Lookup)**

1. Go to https://hashes.com/en/decrypt/hash

2. Paste the hash and submit

3. Result returned instantly:

```bash
     
1ab566b9fa5c0297295743e7c2a6ec27 : Iamtheflag    
     
```

**Method 2:****Hashcat****(Kali)**

Save the hash to a file and run hashcat against rockyou wordlist:

![Terminal session showing the solve](assets/Crack-the-Hash/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ echo "1ab566b9fa5c0297295743e7c2a6ec27" > hash.txt    
     
┌──(zham㉿kali)-[~]    
└─$ hashcat -m 0 -O hash.txt /usr/share/wordlists/rockyou.txt    
     
```

`-m 0` specifies MD5 mode. `-O` enables optimized kernels for better performance.

**Method 3: John the Ripper (Kali)**

```bash
     
┌──(zham㉿kali)-[~]    
└─$ echo "1ab566b9fa5c0297295743e7c2a6ec27" > hash.txt    
     
┌──(zham㉿kali)-[~]    
└─$ john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hash.txt    
     
```

## Key Takeaways

MD5 is a broken hashing algorithm and should never be used to store passwords. Because MD5 hashes are precomputed and stored in massive rainbow tables, any common password hashed with MD5 can be reversed instantly using online tools like hashes.com or CrackStation.

## Flag

```bash
     
Iamtheflag    
     
```
