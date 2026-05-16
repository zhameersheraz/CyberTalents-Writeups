# Crash — CyberTalents Writeup

**Challenge:** Crash  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 5106  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `fuzzing`

---

## Challenge Description

> *"enter a lot of random trash till the application crash"*

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| **Challenge name** | Crash — the application **crashes** |
| **Description** | Entering a lot of **random trash** until the application crashes |

### Step 2: OSINT / General Knowledge

The description is the textbook definition of one of the most important vulnerability discovery techniques:

**Fuzzing** — also known as **fuzz testing** — is an automated software testing technique where large amounts of random, malformed, or unexpected data (called "fuzz") is fed into an application to find crashes, bugs, or security vulnerabilities. Key facts:

- 🗑️ The term **"random trash"** in the description refers to the **fuzz** — random or malformed input data
- 💥 The goal is to make the application **crash**, which reveals a potential vulnerability such as a buffer overflow, memory corruption, or unhandled exception
- 🤖 Fuzzing is usually **automated** — tools generate and send thousands of inputs automatically
- 🛠️ Popular fuzzing tools include **AFL (American Fuzzy Lop)**, **Boofuzz**, **Peach Fuzzer**, and **libFuzzer**
- 🔍 Fuzzing is widely used to find vulnerabilities in browsers, operating systems, network protocols, and file parsers
- 🏆 Many critical real-world vulnerabilities have been discovered through fuzzing

### Step 3: Format the Answer

The flag is the name of this technique:

```
fuzzing
```

---

## Flag

```
fuzzing
```

---

## Key Takeaway

This is a **General Knowledge** challenge. Fuzzing is one of the most powerful and widely used techniques in vulnerability research and security testing. The challenge name **"Crash"** and the description **"random trash till the application crash"** together perfectly describe what fuzzing does — bombard an application with unexpected input until something breaks, exposing a potential security flaw.
