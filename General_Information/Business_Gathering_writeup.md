# Business Gathering — CyberTalents Writeup

**Challenge:** Business Gathering  
**Category:** General Information  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 14272  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** RSAconference  

---

## Description

*"I am a huge cyber security conference that run every year in three places: San Francisco, Singapore and Lately AbuDhabi. Who am I? No spaces in answering"*

## Solution

### Step 1: Analyze the Clues

The challenge gives us three key hints:

| Clue | Detail |
|---|---|
| Type | A huge cybersecurity conference |
| Locations | San Francisco, Singapore, Abu Dhabi |
| Format | No spaces in the answer |

### Step 2: OSINT / General Knowledge

A quick search for *"cybersecurity conference San Francisco Singapore Abu Dhabi"* points directly to one name:

**RSA Conference** — one of the world's largest and most prestigious cybersecurity events, held annually across multiple global locations:

- 🇺🇸 San Francisco, USA (flagship event)
- 🇸🇬 Singapore
- 🇦🇪 Abu Dhabi, UAE
### Step 3: Format the Answer

The challenge specifically says **"No spaces in answering"**, so the answer is written as one word:

```bash
     
RSAconference    
     
```

## Key Takeaways

This is a straightforward **OSINT / General Knowledge** challenge. The trick is knowing (or researching) that RSA Conference is the only major cybersecurity event that operates in all three of those specific cities. The "no spaces" constraint is a formatting hint confirming the answer is a single concatenated string.

## Flag

```bash
     
RSAconference    
     
```
