# Japanese Warrior — CyberTalents Writeup

**Challenge:** Japanese Warrior  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 8215  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `SamuraiSTFU`

---

## Challenge Description

> *"I am a linux distribution with two versions one for Web Penetration Testing and the other for attacking smart grids. What is my smart grid distribution name?"*

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us three key hints:

| Clue | Detail |
|---|---|
| **Challenge name** | Japanese Warrior — pointing to a **Samurai** |
| **Two versions** | One for Web Penetration Testing, one for Smart Grids |
| **Question** | Asking specifically for the **smart grid** distribution name |

### Step 2: OSINT / General Knowledge

A quick search for *"Linux distribution web penetration testing smart grid Japanese"* points directly to one name:

**Samurai** — a Linux-based security distribution that comes in two versions, both named after the Japanese warrior:

- 🗡️ **Samurai WTF** (Web Testing Framework) — a live Linux environment pre-loaded with tools for web penetration testing
- ⚡ **Samurai STFU** (Samurai Smart Grid Security Framework) — a specialized Linux distribution designed specifically for testing and attacking smart grid infrastructure and industrial control systems (ICS/SCADA)

The challenge name **"Japanese Warrior"** is a direct hint pointing to **Samurai** — a legendary Japanese warrior. The question asks specifically for the **smart grid** version.

### Step 3: Format the Answer

The flag is the name of the smart grid distribution:

```
SamuraiSTFU
```

---

## Flag

```
SamuraiSTFU
```

---

## Key Takeaway

This is a **General Knowledge / OSINT** challenge. The key is recognizing the "Japanese Warrior" hint as pointing to Samurai, then knowing that the Samurai Linux project has two versions — WTF for web testing and STFU for smart grid security. Smart grid security (ICS/SCADA) is a specialized and growing field in cybersecurity, making Samurai STFU an important tool to know about.
