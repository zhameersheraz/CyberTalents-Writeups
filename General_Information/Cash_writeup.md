# Cash — CyberTalents Writeup

**Challenge:** Cash  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 4466  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `poisoning`

---

## Challenge Description

> *"I am a type of attacks that used to spread malware. I push data in the cache records of your DNS. I am cache .......?"*

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us three key hints:

| Clue | Detail |
|---|---|
| **Challenge name** | Cash — sounds like **Cache** (DNS cache) |
| **Description** | Pushes malicious data into **DNS cache records** |
| **Fill in the blank** | "I am cache ......?" |

### Step 2: OSINT / General Knowledge

The description fills in directly to one well-known attack type:

**DNS Cache Poisoning** — a cyberattack where an attacker injects malicious/fake DNS records into a DNS resolver's cache, causing users to be redirected to malicious websites without knowing it. Key facts:

- ☠️ Also known as **DNS Spoofing**
- 🌐 DNS (Domain Name System) translates domain names like `google.com` into IP addresses
- 💉 In cache poisoning, the attacker **injects fake records** into the DNS cache — so when a user visits `bank.com`, they are silently redirected to a malicious clone
- 🦠 Used to **spread malware**, steal credentials, and perform **man-in-the-middle attacks**
- 🔍 The challenge name **"Cash"** is a play on **"Cache"** — where the poisoned data is stored
- 🛡️ Defenses include **DNSSEC** (DNS Security Extensions), which digitally signs DNS records to prevent tampering

### Step 3: Format the Answer

The description says "I am cache ......?" — the missing word is:

```
poisoning
```

---

## Flag

```
poisoning
```

---

## Key Takeaway

This is a **General Knowledge** challenge. DNS Cache Poisoning is one of the most dangerous network attacks because it silently redirects users without any visible warning. The challenge name **"Cash"** is a clever wordplay on **"Cache"** — pointing directly to where the attack takes place. Understanding DNS and how it can be manipulated is essential knowledge in cybersecurity.
