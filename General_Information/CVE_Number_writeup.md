# CVE Number — CyberTalents Writeup

**Challenge:** CVE Number  
**Category:** General Information  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 3023  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `CVE-2017-0144`

---

## Challenge Description

> *"What is the CVE ID that is related to EternalBlue"*

**Flag Format:** XXX-XXXX-XXXX

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| **Challenge name** | CVE Number — asking for a specific **CVE ID** |
| **Description** | The CVE ID related to **EternalBlue** |
| **Flag format** | XXX-XXXX-XXXX — matches the CVE format perfectly |

### Step 2: OSINT / General Knowledge

A quick search for *"EternalBlue CVE ID"* points directly to one answer:

**EternalBlue** is one of the most infamous exploits in cybersecurity history. Key facts:

- 🏛️ Originally developed by the **NSA (National Security Agency)** as a cyberweapon
- 💥 Leaked publicly by the hacker group **Shadow Brokers** in April 2017
- 🎯 Targets a critical vulnerability in **Microsoft's SMB (Server Message Block) protocol** — specifically **SMBv1**
- 🦠 Used as the primary weapon in the **WannaCry ransomware attack** (May 2017) which infected over 200,000 systems in 150 countries
- 🔢 Its official CVE ID is **CVE-2017-0144** — reported and patched in **2017**, vulnerability number **0144**
- 🛡️ Microsoft released patch **MS17-010** to fix it — but many unpatched systems were still infected

The CVE format breaks down as:
- **CVE** = Common Vulnerabilities and Exposures
- **2017** = Year it was disclosed
- **0144** = Unique identifier number

### Step 3: Format the Answer

The flag matches the format XXX-XXXX-XXXX exactly:

```
CVE-2017-0144
```

---

## Flag

```
CVE-2017-0144
```

---

## Key Takeaway

This is a **General Knowledge / OSINT** challenge. EternalBlue (CVE-2017-0144) is one of the most important vulnerabilities to know in cybersecurity history — it powered WannaCry, one of the most destructive ransomware attacks ever seen. Knowing how to look up CVE IDs and understanding what they represent is an essential skill for any security professional.
