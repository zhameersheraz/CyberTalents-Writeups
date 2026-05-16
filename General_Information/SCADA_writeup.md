# SCADA — CyberTalents Writeup

**Challenge:** SCADA  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 4835  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `Stuxnet`

---

## Challenge Description

> *"A worm that targeted SCADA Systems"*

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| **Challenge name** | SCADA — the type of system that was targeted |
| **Description** | A **worm** that specifically targeted **SCADA systems** |

### Step 2: OSINT / General Knowledge

A quick search for *"worm targeted SCADA systems"* points directly to one name:

**Stuxnet** — one of the most sophisticated and notorious pieces of malware ever discovered. Key facts:

- 🐛 **Stuxnet** is a malicious computer **worm** first discovered in **2010**
- 🎯 It specifically targeted **SCADA** (Supervisory Control and Data Acquisition) systems — industrial control systems used to manage critical infrastructure
- ☢️ Its primary target was **Iran's Natanz nuclear facility** — it destroyed approximately 1,000 uranium enrichment centrifuges by causing them to spin at incorrect speeds while reporting normal operation to operators
- 🏛️ Widely believed to have been developed jointly by the **United States and Israel** as a cyberweapon
- 🔍 It exploited **four zero-day vulnerabilities** simultaneously — an unprecedented level of sophistication
- 💡 Stuxnet is considered the world's **first known cyberweapon** used in warfare
- 🌍 It marked the beginning of the era of **nation-state cyberattacks** on critical infrastructure

### Step 3: Format the Answer

The flag is the name of this worm:

```
Stuxnet
```

---

## Flag

```
Stuxnet
```

---

## Key Takeaway

This is a **General Knowledge** challenge. Stuxnet is one of the most historically significant pieces of malware ever created — it was the first known cyberweapon to cause physical destruction to real-world infrastructure. It proved that a cyberattack could have the same impact as a physical military strike, forever changing how governments and security professionals think about cyber warfare and the protection of critical infrastructure.
