# CodeBreaker — CyberTalents Writeup

**Challenge:** CodeBreaker
**Category:** Cryptography
**Difficulty:** Easy
**Points:** 50
**Flag:** `flag{YOUGOTTHEADFGVXCIPHER}`
**Platform:** CyberTalents
**Writeup by:** zham

## Description

> Break this cipehr text?

The challenge ships a single text file at `https://dr-hubchallenges.s3.us-west-2.amazonaws.com/Crypto/Breakthis` containing a 42-character string made of only six distinct letters.

```
VAFFGFDAFFGDGDDDAVAAAGAXDAGGGXAFDFFGDDAVFX
```

## Hints

The description literally says "cipehr" instead of "cipher". That is a transposition hint, because the E and H of the word `CIPHER` have been swapped. Combined with the 6-letter alphabet in the file, the giveaway is the World War I era **ADFGVX** cipher.

## Background Knowledge

**ADFGVX cipher** is a German fractionating transposition cipher introduced in 1917 by Fritz Nebel. It was used on March 5, 1918, during the German attack on Paris, and famously cracked by French cryptanalyst Georges-Jean Painvin in June 1918. The letters A, D, F, G, V, X were chosen because their Morse code equivalents are very distinct, which reduced radio transmission errors.

The cipher works in two stages:

1. **Polybius substitution.** A 6x6 grid is filled with 36 characters (the 26 letters of the alphabet plus the 10 digits 0-9). Rows and columns are both labeled `A D F G V X`. Each plaintext character is replaced by the two letters at its row and column.
2. **Columnar transposition.** The resulting sequence of ADFGVX letters is written into a table whose width equals the keyword length, the columns are reordered alphabetically by the keyword, and the final ciphertext is read off column by column, top to bottom.

Decryption reverses both steps. Given the 6 unique letters in our file, identifying the cipher type is the hard part; the rest is mechanical.

## Walkthrough

### Step 1: Download the challenge file

The link in the challenge page is `https://dr-hubchallenges.s3.us-west-2.amazonaws.com/Crypto/Breakthis` (no extension). A normal `Invoke-WebRequest` saves the raw 44-byte text file straight to disk.

```text
┌──(zham㉿kali)-[~/Downloads]
└─$ curl -s https://dr-hubchallenges.s3.us-west-2.amazonaws.com/Crypto/Breakthis -o breakthis.txt

┌──(zham㉿kali)-[~/Downloads]
└─$ cat breakthis.txt
VAFFGFDAFFGDGDDDAVAAAGAXDAGGGXAFDFFGDDAVFX
```

### Step 2: Spot the cipher type

```text
┌──(zham㉿kali)-[~/Downloads]
└─$ cat breakthis.txt | tr -d '\n' | fold -w1 | sort -u
A
D
F
G
V
X
```

Exactly six distinct letters, and the description "cipehr" itself is "cipher" with two letters swapped. That is the ADFGVX signature.

### Step 3: Decode with dcode.fr

Open the ADFGVX Cipher page at `https://www.dcode.fr/adfgvx-cipher`, paste the ciphertext, and click **Decrypt**. dcode ships the standard 6x6 grid (A-Z then 0-9) by default, and the `Permutation brute-force` button is enough to recover the key for a challenge of this size.

```text
┌──(zham㉿kali)-[~/Downloads]
└─$ xdg-open "https://www.dcode.fr/adfgvx-cipher"
# paste VAFFGFDAFFGDGDDDAVAAAGAXDAGGGXAFDFFGDDAVFX
# click "Permutations Brute-force"
# plaintext: YOUGOTTHEADFGVXCIPHER
```

If you prefer staying in the terminal, drop the ciphertext into the Python implementation below.

### Step 4: Submit the flag

The platform wraps the plaintext in `flag{...}`.

```text
┌──(zham㉿kali)-[~/Downloads]
└─$ echo "flag{YOUGOTTHEADFGVXCIPHER}" | xclip -selection clipboard
```

Paste it into the Answer box on the challenge page and submit. The page goes green.

## What Happened Internally

The 42-character ciphertext is a sequence of 21 ADFGVX bigrams. Reversing the columnar transposition reconstructs the original bigram stream, and looking each bigram up in the 6x6 grid spells out the plaintext. The challenge name and the swapped-letter description were both nudges toward recognising the cipher.

| Step              | What it does                                                       | Result                                                  |
|-------------------|--------------------------------------------------------------------|---------------------------------------------------------|
| Spot the alphabet | 6 distinct letters only                                            | ADFGVX signature                                        |
| Identify cipher   | Description "cipehr" is a transposition hint                       | ADFGVX                                                  |
| Un-transpose      | Reverse the columnar permutation produced by the keyword          | Original ADFGVX bigram stream                           |
| Polybius decode   | Map each bigram to a row+column in the 6x6 grid                    | `YOUGOTTHEADFGVXCIPHER`                                 |
| Wrap the flag     | CyberTalents format                                                | `flag{YOUGOTTHEADFGVXCIPHER}`                           |

## Tools Used

| Tool                 | Purpose                                                                                  |
|----------------------|------------------------------------------------------------------------------------------|
| curl                 | Download the challenge text file                                                         |
| tr / sort / fold     | Confirm the alphabet consists of exactly the six ADFGVX letters                          |
| dcode.fr ADFGVX tool | Permutation brute-force plus the standard 6x6 grid to recover the plaintext              |
| xclip                | Copy the final flag to the clipboard                                                     |
| Web browser          | Submit the flag on the CyberTalents challenge page                                       |

## Key Takeaways

- A ciphertext made of exactly six distinct letters, especially the A, D, F, G, V, X set, is almost certainly ADFGVX.
- The `cipehr` mis-spelling in the description is a direct hint: it is the word `CIPHER` with two letters swapped, which mirrors what ADFGVX does to the plaintext via columnar transposition.
- For short challenge ciphertexts, dcode's permutation brute-force is enough; you do not need the original German keyword.
- Final wordplay: the plaintext reads "you got the ADFGVX cipher", a self-aware nudge from the challenge author that you found the right cipher.
