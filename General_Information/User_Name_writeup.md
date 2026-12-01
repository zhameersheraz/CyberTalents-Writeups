# User Name — CyberTalents Writeup

**Challenge:** User Name  
**Category:** General Information  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 4705  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** root  

---

## Description

*"He is a user name or account that by default has access to all commands and files on a Linux or other Unix-like operating system."*

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| Challenge name | User Name — asking for a specific username |
| Description | A user that has access to all commands and files on Linux/Unix by default |

### Step 2: OSINT / General Knowledge

The description is the exact definition of the most powerful account in any Linux or Unix-like system:

**root** — the superuser account on Linux and Unix-like operating systems. Key facts:

- 👑 **root** is the most privileged account on the system — it has unrestricted access to all commands, files, directories, and system resources
- 🐧 Found on **Linux, Unix, macOS**, and any other Unix-like operating system
- ⚠️ Running as root is dangerous — a mistake or malware with root access can destroy the entire system
- 🔧 In Kali Linux, you can see the root prompt:
```bash
     
┌──(root㉿kali)-[~]    
└─#    
     
```

- 🔐 Regular users must use `sudo` to temporarily gain root privileges for specific commands
- 🏠 The root user's home directory is `/root` — not `/home/username` like regular users
- 🎯 In penetration testing, gaining root access (called **privilege escalation**) is often the ultimate goal of an attack
### Step 3: Format the Answer

The flag is the username of the superuser account:

```bash
     
root    
     
```

## Key Takeaways

This is a **General Knowledge** challenge. **root** is the most fundamental concept in Linux security — it is the superuser account with unlimited power over the system. In cybersecurity, gaining root access is the ultimate goal of privilege escalation attacks. Understanding how root works and how to protect it is essential knowledge for any security professional.

## Flag

```bash
     
root    
     
```
