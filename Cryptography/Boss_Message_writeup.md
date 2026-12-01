# Boss Message — CyberTalents Writeup

**Challenge:** Boss Message  
**Category:** Cryptography  
**Difficulty:** Medium  
**Points:** 100  
**Solves:** 102  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** Flag{Y3s-Th@t-1s-1t}  

---

## Description

*"Our boss likes to play tricks and test our crypto skills, he sent this file and there's a prize to whoever find the hidden message, can you help me."*

**FLAG Format:** `Flag{``flagbody``}`

## Solution

### Step 1: Inspect the ZIP

We download `Boss_Message.zip` and immediately notice it's password-protected. Listing its contents reveals two files inside:

![Terminal session showing the solve](assets/Boss-Message/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ unzip -l Boss_Message.zip    
Archive:  Boss_Message.zip    
  Length      Date    Time    Name    
---------  ---------- -----   ----    
    17129  2018-12-11 18:31   This_May_Help.jpg    
       20  2018-12-11 17:55   2^2    
---------                     -------    
    17149                     2 files    
     
```

Two interesting things stand out:

- `This_May_Help.jpg` — the name is a direct hint: *"this may help"*
- `2^2` — a weird filename. Mathematically, 2² = **4**, but more on this later
### Step 2: Crack the ZIP Password

The archive is encrypted, so we run `fcrackzip` to brute-force the password:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ fcrackzip -u -b -c 'aA1!' -l 1-5 Boss_Message.zip    
     
PASSWORD FOUND!!!!: pw == 1337    
     
```

The password is **`1337`** (leet speak — classic CTF style).

### Step 3: Extract the Files

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ unzip -P 1337 Boss_Message.zip    
Archive:  Boss_Message.zip    
  inflating: This_May_Help.jpg    
  inflating: 2^2    
     
```

Now we read the `2^2` file:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cat '2^2'    
Rzrm{Y3f-Fv@k-1y-1t}    
     
```

That's clearly an encrypted flag. The structure `Rzrm``{...}` mirrors `Flag{...}`, so we know it maps to our target format.

### Step 4: Extract the Hidden Message from the Image

The filename `This_May_Help.jpg` is a strong hint to check for **steganography**. We try `steghide` with no passphrase:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ steghide extract -sf This_May_Help.jpg -p ""    
wrote extracted data to "Notes.txt"    
     
```

No passphrase needed! Reading `Notes.txt`:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cat Notes.txt    
Hello,    
Glad you arrived here, you've made a great shot in this CTF so far.    
You know vigenere our colleague is not coming today .. can you replace him for today only?    
     
Your Boss,    
Jon    
     
```

Two key takeaways from this note:

1. **Cipher type:** Vigenère — mentioned explicitly by name

2. **Key:** The boss is **Jon Morgan** — surname `MORGAN` is the Vigenère key

### Step 5: Decrypt the Vigenère Cipher

Now we know the cipher and the key. Let's decrypt `Rzrm``{Y3f-Fv@k-1y-1t}` using key `MORGAN`.

We can verify the key manually — comparing ciphertext vs plaintext letter by letter (skipping non-alpha characters):

| Cipher | Plain | Key shift | Key letter |
|---|---|---|---|
| R | F | 12 | M |
| z | l | 14 | O |
| r | a | 17 | R |
| m | g | 6 | G |
| Y | Y | 0 | A |
| f | s | 13 | N |
| ... | ... | (repeats) | MORGAN... |

Using Python to decrypt:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "    
def vigenere_decrypt(ciphertext, key):    
    key = key.upper()    
    result = []    
    key_idx = 0    
    for c in ciphertext:    
        if c.isalpha():    
            shift = ord(key[key_idx % len(key)]) - ord('A')    
            if c.isupper():    
                decrypted = chr((ord(c) - ord('A') - shift) % 26 + ord('A'))    
            else:    
                decrypted = chr((ord(c) - ord('a') - shift) % 26 + ord('a'))    
            result.append(decrypted)    
            key_idx += 1    
        else:    
            result.append(c)    
    return ''.join(result)    
     
print(vigenere_decrypt('Rzrm{Y3f-Fv@k-1y-1t}', 'MORGAN'))    
"    
Flag{Y3s-Th@t-1s-1t}    
     
```

## Key Takeaways

- **Always check filenames** — both `This_May_Help.jpg` and `2^2` were direct hints pointing to the next steps
- **Steganography** doesn't always need a password — always try an empty passphrase first
- **Vigenère cipher** is a classic polyalphabetic substitution cipher — once you know the key, decryption is trivial
- **CTF passwords** love leet speak — `1337` is a staple to try early in brute-forcing

## Flag

```bash
     
Flag{Y3s-Th@t-1s-1t}    
     
```

## Full Attack Chain

```bash
     
Boss_Message.zip (password-protected)    
        │    
        ├── fcrackzip brute force → password: 1337    
        │    
        ├── This_May_Help.jpg    
        │       └── steghide (no passphrase) → Notes.txt    
        │               └── "You know vigenere ... Jon Morgan"    
        │                       ├── Cipher: Vigenère    
        │                       └── Key: MORGAN    
        │    
        └── 2^2 (file)    
                └── Ciphertext: Rzrm{Y3f-Fv@k-1y-1t}    
                        └── Vigenère decrypt (key=MORGAN)    
                                └── Flag{Y3s-Th@t-1s-1t} ✓    
     
```
