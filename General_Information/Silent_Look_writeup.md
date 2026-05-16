# Silent Look — CyberTalents Writeup

**Challenge:** Silent Look  
**Category:** General Information  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 3138  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `passive information gathering`

---

## Challenge Description

> *"Gathering as much information as possible without establishing contact between the pen tester and the target which you are collecting information."*

**Flag Format:** XXXXXXX XXXXXXXXXX XXXXXXXX

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us three key hints:

| Clue | Detail |
|---|---|
| **Challenge name** | Silent Look — gathering info **silently**, without being detected |
| **Description** | Gathering information **without establishing contact** with the target |
| **Flag format** | Three words — XXXXXXX XXXXXXXXXX XXXXXXXX |

### Step 2: OSINT / General Knowledge

The description perfectly defines one phase of penetration testing:

**Passive Information Gathering** — the process of collecting as much information as possible about a target without directly interacting with or contacting the target system. Key facts:

- 🤫 The challenge name **"Silent Look"** perfectly describes passive recon — you look without making noise or leaving a trace
- 🚫 **No direct contact** with the target — the target has no idea they are being researched
- 🔍 Techniques include searching **public records, WHOIS lookups, Google dorking, social media, job postings, DNS records, Shodan**, and more
- 🆚 Opposite of **Active Information Gathering** — which involves direct interaction like port scanning, which can be detected
- 📋 This is the **first phase** of any penetration test or ethical hacking engagement
- 🛠️ Common tools: **Maltego, theHarvester, Recon-ng, WHOIS, Shodan**

### Step 3: Format the Answer

The flag format is three words matching XXXXXXX XXXXXXXXXX XXXXXXXX:

```
passive information gathering
```

---

## Flag

```
passive information gathering
```

---

## Key Takeaway

This is a **General Knowledge / Penetration Testing** challenge. Passive information gathering is the safest and stealthiest phase of a penetration test — it leaves no trace on the target's systems since there is no direct interaction. The challenge name **"Silent Look"** perfectly captures this — you are watching from a distance without ever making contact. Understanding the difference between passive and active reconnaissance is fundamental to ethical hacking methodology.
