# security model — CyberTalents Writeup

**Challenge:** security model  
**Category:** General Information  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 3744  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `CIA`

---

## Challenge Description

> *"is a **model** designed to guide policies for information security within an organization"*

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| **Challenge name** | security model — a well-known **security model** |
| **Description** | A model that **guides information security policies** within an organization |

### Step 2: OSINT / General Knowledge

The description is the textbook definition of the most fundamental model in all of information security:

**CIA** — the **CIA Triad** — the core security model that forms the foundation of all information security policies and practices. It stands for:

- 🔒 **C — Confidentiality** — ensuring information is only accessible to those authorized to see it (e.g. encryption, access controls)
- ✅ **I — Integrity** — ensuring information is accurate and has not been tampered with (e.g. hashing, checksums)
- 🌐 **A — Availability** — ensuring information and systems are accessible when needed (e.g. backups, redundancy, DDoS protection)

Key facts about the CIA Triad:

- 📋 It is the **foundational model** used to guide security policies in every organization worldwide
- 🏛️ Used as the basis for security frameworks like **ISO 27001, NIST, and COBIT**
- 🎯 Every security control, policy, and decision in an organization maps back to protecting one or more of these three properties
- ⚔️ Every cyberattack targets at least one of the three: ransomware attacks **Availability**, data breaches attack **Confidentiality**, and tampering attacks attack **Integrity**

### Step 3: Format the Answer

The flag is the abbreviation of this security model:

```
CIA
```

---

## Flag

```
CIA
```

---

## Key Takeaway

This is a **General Knowledge** challenge. The CIA Triad is the most fundamental concept in all of information security — every security decision, policy, and control exists to protect Confidentiality, Integrity, or Availability. Understanding the CIA Triad is the first thing taught in any cybersecurity course and is essential knowledge for every security professional.
