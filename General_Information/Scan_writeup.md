# Scan — CyberTalents Writeup

**Challenge:** Scan  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 6301  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** nmap  

---

## Description

*"One of the famous, free port scanner. Who am i?"*

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| Challenge name | Scan — referring to port scanning |
| Description | One of the most famous and free port scanners |

### Step 2: OSINT / General Knowledge

A quick search for *"famous free port scanner"* points directly to one tool:

**Nmap** (Network Mapper) — the world's most famous free and open-source network scanning tool used by security professionals, penetration testers, and hackers worldwide. Key facts:

- 🌐 **Nmap** stands for **Network Mapper**
- 💰 Completely **free and open-source**
- 🔍 Used to discover **open ports**, running **services**, **operating systems**, and **hosts** on a network
- 🛡️ Used by both **attackers** (for reconnaissance) and **defenders** (for network auditing)
- 📜 First released in **1997** by Gordon Lyon (also known as Fyodor)
- 🎬 So famous it has been featured in movies like **The Matrix Reloaded** and **Die Hard 4**
- 🖥️ Available on **Linux, Windows, and macOS**
- 🔧 Basic usage in Kali:
![Terminal session showing the solve](assets/Scan/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ nmap <target>    
     
```

### Step 3: Format the Answer

The flag is the name of this tool:

```bash
     
nmap    
     
```

## Key Takeaways

This is a **General Knowledge** challenge. Nmap is one of the most essential tools in cybersecurity and penetration testing — it is almost always the **first step** in any reconnaissance phase. Knowing Nmap and its capabilities is fundamental knowledge for anyone pursuing cybersecurity or CTF competitions.

## Flag

```bash
     
nmap    
     
```
