# Capture — CyberTalents Writeup

**Challenge:** Capture  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 6120  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** wireshark  

---

## Description

*"Network analysis tool used to captured packets and present it in readable format"*

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| Challenge name | Capture — referring to packet capturing |
| Description | A network analysis tool that captures packets and presents them in readable format |

### Step 2: OSINT / General Knowledge

A quick search for *"network analysis tool packet capture readable format"* points directly to one tool:

**Wireshark** — the world's most widely used free and open-source network protocol analyzer. Key facts:

- 🦈 **Wireshark** was originally named **Ethereal**, renamed in 2006
- 💰 Completely **free and open-source**
- 📦 Captures **live network packets** and displays them in a human-readable format
- 🔍 Can analyze hundreds of protocols including **TCP, UDP, HTTP, DNS, FTP**, and more
- 🖥️ Available on **Linux, Windows, and macOS**
- 🛡️ Used by security professionals for **network troubleshooting**, **traffic analysis**, and **intrusion detection**
- 🎯 A staple tool in **CTF competitions**, especially in the Forensics and Network categories
- 🔧 Basic usage in Kali:
![Terminal session showing the solve](assets/Capture/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ wireshark    
     
```

Or to capture from terminal:

```bash
     
┌──(zham㉿kali)-[~]    
└─$ wireshark -i eth0    
     
```

### Step 3: Format the Answer

The flag is the name of this tool:

```bash
     
wireshark    
     
```

## Key Takeaways

This is a **General Knowledge** challenge. Wireshark is one of the most essential tools in cybersecurity — it lets you see exactly what is happening on a network at the packet level. The challenge name **"Capture"** directly refers to Wireshark's core function of **packet capturing**, and the description matches its definition perfectly.

## Flag

```bash
     
wireshark    
     
```
