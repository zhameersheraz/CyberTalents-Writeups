# Greeks — CyberTalents Writeup

**Challenge:** Greeks  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 10361  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** Steganography  

---

## Description

*"The art of hiding messages or information inside other image / text or data"*

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| Challenge name | Greeks — pointing to a word with Greek origins |
| Description | The art of hiding messages inside other image / text or data |

### Step 2: OSINT / General Knowledge

The description is the textbook definition of one word in cybersecurity:

**Steganography** — the practice of hiding secret messages or information within another non-secret file, image, text, or data so that only the sender and intended recipient know it exists. Key facts:

- 📜 The word comes from **Greek**: *steganos* (στεγανός) meaning **"covered or hidden"** + *graphia* (γραφή) meaning **"writing"**
- 🖼️ Common techniques include hiding data inside **images, audio files, video files, or text**
- 🔍 Unlike encryption (which scrambles data), steganography **hides the existence** of the message entirely
- 🏺 The concept dates back to **ancient Greece**, where messages were hidden on wooden tablets covered in wax, or even tattooed on shaved heads and concealed by regrown hair
- 💻 In modern CTFs, steganography challenges often involve extracting hidden data from image or audio files using tools like `steghide`, `binwalk`, or `exiftool`
The challenge name **"Greeks"** directly hints at the **Greek etymology** of the word.

### Step 3: Format the Answer

The flag is the name of this technique:

```bash
     
Steganography    
     
```

## Key Takeaways

This is a **General Knowledge** challenge testing familiarity with core cybersecurity terminology. Steganography is one of the fundamental concepts in CTF competitions — it has its own entire category of challenges. Knowing both its definition (*hiding data inside other data*) and its Greek roots (*steganos + graphia*) makes this challenge instantly solvable.

## Flag

```bash
     
Steganography    
     
```
