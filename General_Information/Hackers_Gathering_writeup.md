# Hackers Gathering — CyberTalents Writeup

**Challenge:** Hackers Gathering  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 25  
**Solves:** 16064  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `DEFCON`

---

## Challenge Description

> *"I am a cyber security conference that run in August every year in Las Vegas. I am the largest gathering for Hackers in the whole world. No Credit cards, no online booking, Only Cash allowed. Who am I?"*

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us four key hints:

| Clue | Detail |
|---|---|
| **Type** | A cybersecurity conference |
| **Location** | Las Vegas |
| **Month** | Every August |
| **Payment** | Cash only, no credit cards, no online booking |

### Step 2: OSINT / General Knowledge

A quick search for *"hacker conference Las Vegas August cash only"* points directly to one name:

**DEF CON** — the largest and most well-known hacker conference in the world, held every year in Las Vegas every August. It is famously known for:

- 🎰 Taking place in **Las Vegas, Nevada, USA**
- 📅 Held every **August** since 1993
- 💵 **Cash only** — no credit cards, no online ticket booking
- 🌍 Attracting tens of thousands of hackers, security researchers, and government officials from around the world

### Step 3: Format the Answer

The flag is the conference name written as one word with no spaces:

```
DEFCON
```

---

## Flag

```
DEFCON
```

---

## Key Takeaway

This is a straightforward **OSINT / General Knowledge** challenge. The combination of clues — Las Vegas, August, largest hacker gathering, and cash-only policy — all point exclusively to DEF CON. The cash-only detail is the most unique identifier since it is one of the most famous quirks of the conference, making it instantly recognizable to anyone in the cybersecurity community.
