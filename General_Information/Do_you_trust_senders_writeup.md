# Do you trust senders — CyberTalents Writeup

**Challenge:** Do you trust senders  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 3483  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** spoofing  

---

## Description

*"Receive malware from a known person. What is the attack type?"*

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| Challenge name | Do you trust senders — questioning trust in who sent the message |
| Description | Receiving malware from someone who appears to be a known person |

### Step 2: OSINT / General Knowledge

The key word in the description is **"known person"** — the sender appears to be someone you trust, but they are not who they claim to be. This is the definition of:

**Spoofing** — a type of attack where an attacker disguises themselves as a known or trusted source to trick the victim into opening malicious content, clicking a link, or executing malware. Key facts:

- 🎭 **Spoofing** means **faking an identity** — the attacker impersonates a trusted sender
- 📧 The most common form is **email spoofing** — forging the "From" field to make an email appear to come from someone the victim knows
- 🦠 In this challenge, the spoofed sender delivers **malware** to the victim who trusts the source
- 🌐 Other types of spoofing include **IP spoofing**, **DNS spoofing**, **ARP spoofing**, and **caller ID spoofing**
- 🔍 The challenge name **"Do you trust senders"** directly asks whether you blindly trust who an email or message appears to be from
### Step 3: Format the Answer

The flag is the name of this attack type:

```bash
     
spoofing    
     
```

## Key Takeaways

This is a **General Knowledge** challenge. The critical insight is the phrase **"known person"** — the victim receives malware from someone they think they know, meaning the attacker has faked that person's identity. This is **spoofing**. Always verify the actual sender address and never blindly trust who a message claims to be from — the display name and the real sender address can be completely different.

## Flag

```bash
     
spoofing    
     
```
