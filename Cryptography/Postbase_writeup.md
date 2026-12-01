# Postbase — CyberTalents Writeup

**Challenge:** Postbase  
**Category:** Cryptography  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 3227  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** FLAG{B453_61X7Y_4R}  

---

## Description

"We got this letters and numbers and don't understand them. Can you?"

```bash
R[corrupted]BR3tCNDUzXzYxWDdZXzRSfQ==
```

**FLAG Format:** `FLAG{``flagbody``}`

## Solution

### Step 1: Identify the Encoding

Looking at the string, two things immediately stand out:

- The string ends with `==` — this is **Base64 padding**, a dead giveaway
- The challenge name is **"****Postbase****"** — a direct hint pointing to **Base64**
Base64 is an encoding scheme that converts binary data into ASCII text using 64 characters (A–Z, a–z, 0–9, +, /). The `=` or `==` at the end is padding added when the input length isn't a multiple of 3 bytes.

### Step 2: Figure Out the Corrupted Character

The string has `[corrupted]` hiding one character:

```bash
     
R[corrupted]BR3tCNDUzXzYxWDdZXzRSfQ==    
     
```

⚠️ **Important:** Do NOT decode this as-is. The full correct string must be restored first before decoding — otherwise you will get garbage output and a `base64: invalid input` error like this:

┌──(zham㉿kali)-[~/CyberTalents-Writeups]
└─$ echo "BR3tCNDUzXzYxWDdZXzRSfQ==" | base64 -d
���|��`�e|�I�base64: invalid input

This happens because the string is incomplete — it is missing the characters before `BR3t`.

**How to recover the corrupted character:**

We know CyberTalents flags always start with `FLAG{`. Since this is Base64, we can encode `FLAG{` ourselves to see what the beginning of the encoded string should look like:

![Terminal session showing the solve](assets/Postbase/session.png)

```bash
     
┌──(zham㉿kali)-[~/CyberTalents-Writeups]    
└─$ python3 -c "import base64; print(base64.b64encode(b'FLAG{').decode())"    
RkxBR3s=    
     
```

So `FLAG{` encodes to `RkxBR3s`. Now compare that to what the challenge gives us:

```bash
     
Challenge string:  R[corrupted]BR3tCNDUzXzYxWDdZXzRSfQ==    
FLAG{ encodes to:  R k x B R 3 s ...    
                     ^    
                     [corrupted] = k    
     
```

The corrupted character is **`k`**. So the full restored string is:

```bash
     
RkxBR3tCNDUzXzYxWDdZXzRSfQ==    
     
```

📝 **Note:** The challenge string shows `R3t` after the corrupted part, not `R3s` — that is because the characters after `FLAG{` are part of the flag body (e.g. `B`, `4`, `5`...), which change the encoding. What matters is that the first 4 characters `RkxB` are fixed because they always come from `FLA` in `FLAG`.

### Step 3: Decode the Base64

Now that we have the full correct string, we can decode it.

**Method 1: Kali Terminal**

```bash
     
┌──(zham㉿kali)-[~/CyberTalents-Writeups]    
└─$ echo "RkxBR3tCNDUzXzYxWDdZXzRSfQ==" | base64 -d    
FLAG{B453_61X7Y_4R}    
     
```

**Method 2: Python**

```bash
     
┌──(zham㉿kali)-[~/CyberTalents-Writeups]    
└─$ python3 -c "import base64; print(base64.b64decode('RkxBR3tCNDUzXzYxWDdZXzRSfQ==').decode())"    
FLAG{B453_61X7Y_4R}    
     
```

**Method 3:****CyberChef****(No Coding Required)**

1. Go to https://gchq.github.io/CyberChef/

2. Search for **"From Base64"** and drag it into the recipe

3. Paste `RkxBR3tCNDUzXzYxWDdZXzRSfQ==` into the Input box

4. Click **Bake**

5. Output instantly shows: `FLAG{B453_61X7Y_4R}`

## Key Takeaways

This challenge teaches **encoding recognition** — one of the most important first steps in any CTF crypto challenge. The two clues were hiding in plain sight: the `==` padding at the end of the string and the challenge name "Postbase" both point directly to Base64. The `[corrupted]` character was recovered by encoding the known flag prefix `FLAG{` and comparing it to the visible part of the string — a technique called **known-plaintext recovery**. Base64 is not encryption — it is just encoding, and it is trivially reversible with any tool.
