# Distribution — CyberTalents Writeup

**Challenge:** Distribution  
**Category:** General Information  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 3472  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `KaliLinux`

---

## Challenge Description

> *"Debian-based distribution with a collection of security and forensics tools. It features timely security updates, support for the ARM architecture. The flag without spaces"*

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us four key hints:

| Clue | Detail |
|---|---|
| **Challenge name** | Distribution — referring to a Linux **distro** |
| **Base** | **Debian-based** |
| **Purpose** | Collection of **security and forensics tools** |
| **Features** | Timely security updates, **ARM architecture** support |
| **Format** | No spaces in the answer |

### Step 2: OSINT / General Knowledge

All four clues point directly to one well-known Linux distribution:

**Kali Linux** — the world's most popular Debian-based Linux distribution specifically designed for penetration testing, ethical hacking, and digital forensics. Key facts:

- 🐉 Developed and maintained by **Offensive Security**
- 🏗️ Built on **Debian** — a stable and widely used Linux base
- 🛠️ Comes pre-installed with **600+ security and forensics tools** including Nmap, Metasploit, Wireshark, Burp Suite, and more
- 🔄 Features **timely security updates** — tools are kept up to date
- 📱 Supports **ARM architecture** — can run on devices like Raspberry Pi
- 🖥️ Available as a live bootable OS, VM image, WSL, and mobile (NetHunter)
- 🎯 The go-to OS for **CTF competitions** and penetration testing

### Step 3: Format the Answer

The challenge says **"The flag without spaces"** — so the two words are written together:

```
KaliLinux
```

---

## Flag

```
KaliLinux
```

---

## Key Takeaway

This is a **General Knowledge** challenge. Kali Linux is the most recognized operating system in the cybersecurity and ethical hacking community. Its combination of being Debian-based, having hundreds of pre-installed security tools, supporting ARM, and receiving timely updates makes it uniquely identifiable. If you are doing CTFs or penetration testing, Kali Linux is the standard starting point.
