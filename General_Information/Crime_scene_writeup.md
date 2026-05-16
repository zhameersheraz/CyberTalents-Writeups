# Crime scene — CyberTalents Writeup

**Challenge:** Crime scene  
**Category:** General Information  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 3914  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `Forensics`

---

## Challenge Description

> *"Process of analyzing and investigating computer devices, on suspecting that such devices may have been used in a cybercrime"*

**Flag Format:** XXXXXXXXX (9 characters)

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us three key hints:

| Clue | Detail |
|---|---|
| **Challenge name** | Crime scene — investigating a **crime** |
| **Description** | Analyzing and investigating computer devices used in a **cybercrime** |
| **Flag format** | XXXXXXXXX — exactly **9 characters** |

### Step 2: OSINT / General Knowledge

The description is the exact definition of one field in cybersecurity:

**Forensics** — specifically **Digital Forensics** — the process of collecting, preserving, analyzing, and presenting digital evidence from computer devices suspected of being involved in a crime. Key facts:

- 🔍 The challenge name **"Crime scene"** directly refers to digital forensics — treating a computer like a crime scene
- 💻 Digital forensics involves analyzing **hard drives, memory, logs, network traffic, mobile devices**, and more
- ⚖️ Evidence must be collected in a **forensically sound** manner to be admissible in court
- 🏛️ Used by **law enforcement, incident response teams**, and **cybersecurity investigators**
- 🛠️ Common digital forensics tools include **Autopsy, FTK (Forensic Toolkit), Volatility** (memory forensics), and **dd** (disk imaging)
- 📋 The process follows strict steps: **Identification → Preservation → Collection → Analysis → Reporting**
- 🎯 In CTF competitions, Forensics challenges involve recovering hidden data from images, memory dumps, network captures, and corrupted files

The flag format **XXXXXXXXX (9 characters)** confirms the answer — **Forensics** is exactly 9 characters.

### Step 3: Format the Answer

The flag is the name of this field:

```
Forensics
```

---

## Flag

```
Forensics
```

---

## Key Takeaway

This is a **General Knowledge** challenge. Digital Forensics is a critical field in cybersecurity — it is what investigators use to determine what happened after a cyberattack or crime. The challenge name **"Crime scene"** is a perfect analogy — just like police investigators analyze a physical crime scene for evidence, digital forensics investigators analyze computer devices for digital evidence.
