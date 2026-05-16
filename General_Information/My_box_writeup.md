# My box — CyberTalents Writeup

**Challenge:** My box  
**Category:** General Information  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 5186  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `black`

---

## Challenge Description

> *"I am a professional pen tester. I do not need to know any information from the customer. I do ....box pen test"*

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| **Challenge name** | My box — referring to a type of **box** in pen testing |
| **Description** | A pen tester who needs **zero information** from the customer |

### Step 2: OSINT / General Knowledge

In penetration testing, there are three types of testing approaches named after boxes:

| Type | Information Given | Description |
|---|---|---|
| ⬛ **Black box** | None | Tester has zero knowledge of the system |
| 🔲 **Grey box** | Partial | Tester has some knowledge of the system |
| ⬜ **White box** | Full | Tester has complete knowledge of the system |

The description says **"I do not need to know any information from the customer"** — this perfectly matches **Black box** testing, where the pen tester goes in completely blind with no prior knowledge of the target system, simulating a real-world external attacker.

### Step 3: Format the Answer

The flag is the type of box:

```
black
```

---

## Flag

```
black
```

---

## Key Takeaway

This is a **General Knowledge** challenge testing familiarity with penetration testing methodology. The three box types (black, grey, white) are fundamental concepts in ethical hacking. **Black box** is the most realistic simulation of a real attack — the tester has no inside information, just like an actual attacker would not.
