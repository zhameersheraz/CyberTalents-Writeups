# Encoding — CyberTalents Writeup

**Challenge:** Encoding  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 3271  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** base64  

---

## Description

*"What type of this encoded, hashed text 'aGVsbG93b3JsZDEx'?"*

## Solution

### Step 1: Identify the Encoding

Looking at the string `aGVsbG93b3JsZDEx`, two things stand out:

- It only contains letters and numbers — no special characters except possibly `+`, `/`, `=`
- The length and character set match **Base64** encoding
### Step 2: Decode and Confirm

To confirm it is Base64, I decoded it in Kali:

![Terminal session showing the solve](assets/Encoding/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ echo "aGVsbG93b3JsZDEx" | base64 -d    
helloworld11    
     
```

It decodes cleanly to `helloworld11` — confirming this is **Base64** encoding.

You can also verify using **CyberChef**:

1. Go to https://gchq.github.io/CyberChef/

2. Search for **"From Base64"** and drag it into the recipe

3. Paste `aGVsbG93b3JsZDEx` into the Input box

4. Click **Bake**

5. Output shows: `helloworld11`

### Step 3: Format the Answer

The flag is the name of the encoding type:

```bash
     
base64    
     
```

## Key Takeaways

This is a **General Knowledge / Encoding Recognition** challenge. Recognizing Base64 at a glance is an essential skill in CTF competitions. Key identifiers of Base64 are the character set (A–Z, a–z, 0–9, +, /), the `=` or `==` padding at the end, and the length always being a multiple of 4. In this case there is no padding because the decoded output length happens to be a multiple of 3 bytes.

## Flag

```bash
     
base64    
     
```
