# Robot — CyberTalents Writeup

**Challenge:** Robot  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 8534  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** bot  

---

## Description

*"A group or network of machines that are controlled by an attacker to do a certain task"*

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| Challenge name | Robot — shortened to bot |
| Description | A group or network of machines controlled by an attacker to do a certain task |

### Step 2: OSINT / General Knowledge

The description is defining a **botnet** — a network of compromised machines. But the challenge is asking for what each individual compromised machine is called:

**Bot** — short for **robot** — is the term for a single compromised machine that has been infected with malware and is now under the control of an attacker. Key facts:

- 🤖 The word **bot** is a shortening of **robot** — which is exactly why the challenge is named "Robot"
- 🌐 A collection of bots forms a **botnet** (bot + network)
- 👾 Each infected machine is called a **bot** (also sometimes called a **zombie**)
- ⚡ Bots are used by attackers to carry out tasks such as DDoS attacks, sending spam, stealing credentials, or mining cryptocurrency
- 🎮 The attacker controlling the bots is called a **botmaster** or **bot herder**, and they communicate through a **C&C (Command and Control)** server
The challenge name **"Robot"** is a direct hint — strip it down and you get **bot**.

### Step 3: Format the Answer

The flag is what each individual controlled machine is called:

```bash
     
bot    
     
```

## Key Takeaways

This is a **General Knowledge** challenge testing cybersecurity terminology. The key distinction here is that the description defines a **botnet** (the whole network), but the answer is **bot** — the individual compromised machine. The challenge name "Robot" is the giveaway, pointing directly to the shortened form **bot**.

## Flag

```bash
     
bot    
     
```
