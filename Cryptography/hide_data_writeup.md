# Hide Data — CyberTalents Writeup

**Challenge:** Hide Data  
**Category:** Cryptography  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 5380  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** 2j68yfhqlz  

---

## Description

*"I used to hide my data with a classic cypher. can you get the flag hidden inside?**gur* *synt* *vf**2w68lsudym Vg**vf* *cerggl* *rnfl* *gb* *frr* *gur* *synt* *ohg* *pna* *lbh* *frr**vg v**gbbx* *arneyl**1**zvahgr* *gb* *rapbqr* *guvf* *jvgu**EBG13**tbbq* *yhpx* *va* *fbyivat**gung"*

**FLAG Format:** `flagbody` (no braces)

## Solution

### Step 1: Recognize the Cipher

The description says *"classic cypher"* and the ciphertext is full of short garbled English words — `gur`, `vf`, `rnfl`, `frr`. These are dead giveaways for **ROT13**, the simplest letter substitution cipher that shifts every letter by 13 positions.

Another instant tell: `EBG13` in the ciphertext — ROT13 of `ROT13` is `EBG13`. The challenge is literally telling you the cipher inside the ciphertext itself.

| ROT13 | Decoded |
|---|---|
| gur | the |
| synt | flag |
| vf | is |
| EBG13 | ROT13 |

### Step 2: Decode — 3 Ways

#### Method 1: Linux Terminal (Fastest)

![Terminal session showing the solve](assets/Hide-Data/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ echo "gur synt vf 2w68lsudym Vg vf cerggl rnfl gb frr gur synt ohg pna lbh frr vg v gbbx arneyl 1 zvahgr gb rapbqr guvf jvgu EBG13 tbbq yhpx va fbyivat gung" | tr 'A-Za-z' 'N-ZA-Mn-za-m'    
the flag is 2j68yfhqlz It is pretty easy to see the flag but can you see it i took nearly 1 minute to encode this with ROT13 good luck in solving that    
     
```

#### Method 2: Python

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "    
import codecs    
ct = 'gur synt vf 2w68lsudym Vg vf cerggl rnfl gb frr gur synt ohg pna lbh frr vg v gbbx arneyl 1 zvahgr gb rapbqr guvf jvgu EBG13 tbbq yhpx va fbyivat gung'    
print(codecs.decode(ct, 'rot_13'))    
"    
the flag is 2j68yfhqlz It is pretty easy to see the flag but can you see it i took nearly 1 minute to encode this with ROT13 good luck in solving that    
     
```

#### Method 3: CyberChef

1. Go to https://gchq.github.io/CyberChef/

2. Paste the ciphertext into the **Input** box

3. Search for the recipe **"ROT13"** and apply it

4. Output instantly shows the decoded message

### Step 3: Read the Flag

The decoded message reads:

*"**the**flag is **2j68yfhqlz** It is pretty easy to see the flag but can you see it**i**took nearly 1 minute to encode this with ROT13 good luck in solving that"*

The author admits in the hidden message that it took them **1 minute** to encode — and they put the flag in plaintext inside it. The flag is sitting right there.

## Key Takeaways

ROT13 is not encryption — it is a trivial letter substitution that any tool, terminal, or trained eye can reverse in seconds. The tell-tale sign is garbled but almost-readable English words (`gur` = `the`, `vf` = `is`, `synt` = `flag`).

**CTF tip:** When you see scrambled text that looks like broken English, always try ROT13 first. The `tr 'A-Za-z' 'N-ZA-Mn-za-m'` one-liner in bash is the fastest way — no tools needed.

## Flag

```bash
     
2j68yfhqlz    
     
```
