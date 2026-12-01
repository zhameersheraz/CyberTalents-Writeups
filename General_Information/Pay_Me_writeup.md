# Pay Me — CyberTalents Writeup

**Challenge:** Pay Me  
**Category:** General Information  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 10719  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** ransomware  

---

## Description

*"I will lock your machine screen or files till you pay me. Who am i?"*

## Solution

### Step 1: Analyze the Clues

The challenge gives us two very clear behavioral hints:

| Clue | Detail |
|---|---|
| "lock your machine screen or files" | The malware restricts access to your own system/data |
| "till you pay me" | Demands a ransom payment in exchange for restoring access |

### Step 2: General Knowledge / OSINT

This is a straightforward cybersecurity terminology challenge. The description perfectly matches the textbook definition of a specific type of malware.

Breaking it down:

- **"lock your machine screen"** — *Screen lockers* — a form of ransomware that locks the entire OS UI, preventing the user from doing anything
- **"lock your files"** — *Crypto ransomware* — encrypts files (documents, photos, etc.) and holds them hostage
- **"till you pay me"** — Demands a **ransom** — typically in cryptocurrency (Bitcoin, Monero) to remain untraceable
Both behaviors — screen locking and file encryption — fall under the same umbrella malware category:

🔒 **Ransomware** — malicious software that holds a victim's data or system access hostage, demanding payment for restoration.

**Famous real-world examples:**

- 🦠 **WannaCry (2017)** — encrypted files on hundreds of thousands of Windows machines worldwide and demanded Bitcoin
- 🦠 **CryptoLocker** — one of the first widespread crypto-ransomware campaigns
- 🦠 **Petya/NotPetya** — overwrote the Master Boot Record to lock the entire machine
The challenge name **"Pay Me"** is itself a direct reference to the ransom demand — the defining characteristic of this malware class.

### Step 3: Format the Answer

The flag is the name of the malware type:

```bash
     
ransomware    
     
```

## Key Takeaways

This is a **General Knowledge** challenge testing basic cybersecurity literacy. The description is essentially the dictionary definition of ransomware:

*Software that locks/encrypts your system or files and demands payment to restore access.*

No tools needed — just recognizing the behavioral hallmarks of one of the most well-known and damaging malware categories in cybersecurity history. Ransomware has caused billions of dollars in damages globally, making it a fundamental concept every cybersecurity professional must know.

## Flag

```bash
     
ransomware    
     
```
