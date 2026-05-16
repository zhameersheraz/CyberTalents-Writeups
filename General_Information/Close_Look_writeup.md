# Close Look — CyberTalents Writeup

**Challenge:** Close Look  
**Category:** General Information  
**Difficulty:** Medium  
**Points:** 100  
**Solves:** 7589  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `packetrix`

---

## Challenge Description

> *"I am a linux distribution that has many tricks to do packet and traffic analysis. Who am I?"*

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| **Challenge name** | Close Look — looking closely at **packets** |
| **Description** | A Linux distro with many **tricks** to do **packet** and traffic analysis |

### Step 2: OSINT / General Knowledge

The answer is hidden inside the description itself. Look closely at the two key words:

- **"tricks"** + **"packet"** = **Packetrix**

**Packetrix** — a Linux-based live distribution specifically designed for packet capturing and network traffic analysis. Key facts:

- 📦 The name is a combination of **packet** + **tricks** — exactly as described in the challenge
- 🌐 Built around tools for **deep packet inspection** and **network traffic analysis**
- 🔍 The challenge name **"Close Look"** refers to looking closely at network packets — which is exactly what Packetrix is designed to do
- 🛠️ Similar in purpose to other security-focused Linux distros but specialized specifically for packet-level network analysis

### Step 3: Format the Answer

The flag is the name of the Linux distribution:

```
packetrix
```

---

## Flag

```
packetrix
```

---

## Key Takeaway

This is a **General Knowledge / OSINT** challenge. The trick here is reading the description carefully — the answer is literally hidden inside the words **"tricks"** and **"packet"** combining to form **Packetrix**. The challenge name **"Close Look"** is a double hint — both referring to packet inspection and telling you to look closely at the description itself.
