# Intercept — CyberTalents Writeup

**Challenge:** Intercept  
**Category:** General Information  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 5776  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** mitm  

---

## Description

*"the attacker intercept information between receiver and sender. what is the attack name?"*

## Solution

### Step 1: Analyze the Clues

The challenge gives us a clear behavioral description of a well-known attack type:

| Clue | Detail |
|---|---|
| "attacker intercept information" | The attacker is secretly reading/capturing data in transit |
| "between receiver and sender" | The attacker is positioned in the middle of two communicating parties |

### Step 2: General Knowledge / OSINT

This is a fundamental cybersecurity terminology challenge. The description maps directly to one of the most well-known attack categories in networking security.

Breaking it down:

- **Sender** → 📤 → **[Attacker in the middle]** → 📥 → **Receiver**
- The attacker secretly sits between two parties, intercepting and potentially altering communications without either side knowing
- Both the sender and receiver believe they are communicating directly with each other
This is the textbook definition of a **Man-in-the-Middle (MITM)** attack.

**How MITM attacks work:**

- 🕸️ **ARP Spoofing** — attacker poisons the ARP cache to redirect local network traffic through their machine
- 🕸️ **DNS Spoofing** — attacker corrupts DNS responses to redirect victims to malicious servers
- 🕸️ **SSL Stripping** — attacker downgrades HTTPS connections to HTTP, exposing plaintext data
- 🕸️ **Evil Twin (Rogue Wi-Fi)** — attacker sets up a fake access point to intercept all traffic passing through it
The challenge name **"Intercept"** is a direct giveaway — interception between two parties is the defining behavior of a MITM attack.

### Step 3: Format the Answer

The flag is the name of the attack:

```bash
     
mitm    
     
```

## Key Takeaways

This is a **General Knowledge** challenge testing foundational networking security knowledge. A **Man-in-the-Middle attack** is one of the most critical concepts in cybersecurity — where an attacker secretly intercepts and potentially modifies communications between two parties who believe they are talking directly to each other. Defenses include using strong encryption (TLS/HTTPS), certificate pinning, and network monitoring tools.

## Flag

```bash
     
mitm    
     
```
