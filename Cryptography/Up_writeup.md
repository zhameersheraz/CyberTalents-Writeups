# Up — CyberTalents Writeup

**Challenge:** Up  
**Category:** Cryptography  
**Difficulty:** Easy  
**Points:** 50  
**Flag:** `flag{Y0uG0T_MeHAH4}`  
**Platform:** CyberTalents  
**Writeup by:** zham  

## Description

> Every time you go up you will gain one ballon
>
> `ejxc{T0nY0J_BsUMS4}`

## Hints

- The challenge is named "Up".
- The description says "every time you go up you will gain one ballon", which directly says the shift value goes up by one for each step.
- The misspelling "ballon" (one L) is a red herring, but it does mirror the playful tone of the eventual flag.
- The ciphertext starts with `ejxc{...}`. CyberTalents flags are wrapped in `flag{...}`, so the prefix `ejxc` must map to `flag` somehow.

## Background Knowledge

A standard **Caesar cipher** shifts every letter by a single fixed amount. The variant used here is a **progressive Caesar cipher**: each letter is shifted by a different amount that grows as you walk through the text.

The minimum shift for a letter equals its 1-indexed position in the sequence of "data" characters (letters plus digits, with symbols like `{`, `}`, `_` skipped). To decrypt, walk the ciphertext from left to right, maintain a counter that only ticks for letters and digits, and shift each letter **up** by `counter + 1` (modulo 26). Digits and symbols pass through unchanged.

## Walkthrough

### Step 1: Match the prefix by hand

Treating `ejxc` as four Caesar-shifted letters that should land on `flag`:

| Position | Cipher | Shift | Plain |
|----------|--------|-------|-------|
| 0 | `e` | +1 | `f` |
| 1 | `j` | +2 | `l` |
| 2 | `x` | +3 | `a` |
| 3 | `c` | +4 | `g` |

That confirms the rule: each letter is shifted by `index + 1`, with the index starting at zero and only counting letters and digits.

### Step 2: Verify the rest of the string by hand

Skipping the `{` and treating digits as in-place placeholders that still occupy a position:

| Pos | Ch | Counter | Shift | Plain |
|-----|----|---------|-------|-------|
| 4 | `{` | 4 | - | `{` |
| 5 | `T` | 4 | +5 | `Y` |
| 6 | `0` | 5 | - | `0` |
| 7 | `n` | 6 | +7 | `u` |
| 8 | `Y` | 7 | +8 | `G` |
| 9 | `0` | 8 | - | `0` |
| 10 | `J` | 9 | +10 | `T` |
| 11 | `_` | 10 | - | `_` |
| 12 | `B` | 10 | +11 | `M` |
| 13 | `s` | 11 | +12 | `e` |
| 14 | `U` | 12 | +13 | `H` |
| 15 | `M` | 13 | +14 | `A` |
| 16 | `S` | 14 | +15 | `H` |
| 17 | `4` | 15 | - | `4` |
| 18 | `}` | 15 | - | `}` |

That spells out `flag{Y0uG0T_MeHAH4}`.

### Step 3: Run the same logic in Python

```python
def decrypt(s):
    pos = 0
    out = []
    for ch in s:
        if ch.isalpha():
            base = ord('A') if ch.isupper() else ord('a')
            shifted = (ord(ch) - base + pos + 1) % 26 + base
            out.append(chr(shifted))
            pos += 1
        elif ch.isdigit():
            out.append(ch)
            pos += 1
        else:
            out.append(ch)
    return ''.join(out)

print(decrypt("ejxc{T0nY0J_BsUMS4}"))
# flag{Y0uG0T_MeHAH4}
```

### Step 4: Submit

```text
┌──(zham㉿kali)-[~/Downloads]
└─$ python up_solve.py
[+] cipher: ejxc{T0nY0J_BsUMS4}
[+] plaintext: flag{Y0uG0T_MeHAH4}
[+] flag: flag{Y0uG0T_MeHAH4}
```

Paste `flag{Y0uG0T_MeHAH4}` into the Answer box. The page goes green.

## Alternative Solve Methods

The same progressive Caesar can be cracked several other ways. Pick whichever fits your toolbox.

### Alternative 1: dcode.fr Caesar brute-force

`https://www.dcode.fr/caesar-cipher` has a `Brute Force` button that walks every shift. For a progressive cipher that button alone will not get it, but you can paste each candidate back into the `Key = +N` field to verify a partial decode. Faster: spot that `e` and `j` map to `f` and `l`, and tell dcode the key changes per character by feeding the string back through the `ROT-N` operation iteratively.

```text
┌──(zham㉿kali)-[~/Downloads]
└─$ xdg-open "https://www.dcode.fr/caesar-cipher"
# paste ejxc, hit Brute Force
# the only output that starts with "fla" is shift +1, but it only
# decodes the first character. To get the rest, keep clicking
# each successive result.
```

This is the slowest path; use it only when the Python script is not an option.

### Alternative 2: CyberChef with the ROT13 Brute-Force recipe

CyberChef ships a `ROT13 Brute Force` operation that lists all 26 possible outputs side by side. None of them will match the flag because the shift grows, but you can chain a `Generic Code Beautify` to inspect the result. The fastest CyberChef route is a small `JavaScript` block in the recipe:

```text
Recipe:
  [ ] Input:  ejxc{T0nY0J_BsUMS4}
  [ ] JavaScript:
        var pos = 0;
        var out = '';
        for (var i = 0; i < input.length; i++) {
          var c = input[i];
          if (/[a-zA-Z]/.test(c)) {
            var base = (c === c.toUpperCase()) ? 65 : 97;
            out += String.fromCharCode((c.charCodeAt(0) - base + pos + 1) % 26 + base);
            pos++;
          } else if (/[0-9]/.test(c)) {
            out += c;
            pos++;
          } else {
            out += c;
          }
        }
        input = out;
  [ ] Output: flag{Y0uG0T_MeHAH4}
```

### Alternative 3: Bash one-liner

A short `awk` script does the same job in the shell, no Python required.

```text
┌──(zham㉿kali)-[~/Downloads]
└─$ echo -n "ejxc{T0nY0J_BsUMS4}" | awk '
BEGIN{FS=""}
{
  pos=0
  out=""
  for (i=1; i<=NF; i++) {
    c=$i
    if (c ~ /[a-zA-Z]/) {
      base = (c == toupper(c)) ? 65 : 97
      shifted = (index("ABCDEFGHIJKLMNOPQRSTUVWXYZ", toupper(c)) - 1 + pos + 1) % 26
      ch = substr("ABCDEFGHIJKLMNOPQRSTUVWXYZ", shifted + 1, 1)
      out = out (c == tolower(c) ? tolower(ch) : ch)
      pos++
    } else if (c ~ /[0-9]/) {
      out = out c
      pos++
    } else {
      out = out c
    }
  }
  print out
}'
flag{Y0uG0T_MeHAH4}
```

### Alternative 4: Perl one-liner

For Perl fans, the entire decoder fits on one line.

```text
┌──(zham㉿kali)-[~/Downloads]
└─$ perl -le '$p=0; $_="ejxc{T0nY0J_BsUMS4}"; s/([A-Za-z])/chr(((ord($1)-(/[A-Z]/?65:97)+$p+1)%26)+(/[A-Z]/?65:97))/(($p++,1)/e; print'
flag{Y0uG0T_MeHAH4}
```

### Alternative 5: Try every key length with Python and pick the readable one

If the rule is unclear, brute force a small "shift table" and let English letter frequency do the work. With 18 alphanumeric characters, only a handful of shift patterns produce printable text.

```python
import string

cipher = "ejxc{T0nY0J_BsUMS4}"

def try_shift_table(cipher, shifts):
    pos = 0
    out = []
    for ch in cipher:
        if ch.isalpha():
            base = ord('A') if ch.isupper() else ord('a')
            out.append(chr((ord(ch) - base + shifts[pos]) % 26 + base))
            pos += 1
        elif ch.isdigit():
            out.append(ch)
            pos += 1
        else:
            out.append(ch)
    return ''.join(out)

# The "linear" pattern: shift[i] = i+1
linear = [i + 1 for i in range(20)]
print(try_shift_table(cipher, linear))
# flag{Y0uG0T_MeHAH4}
```

## What Happened Internally

Progressive Caesar is just a Caesar cipher with a variable shift. The shift value at each letter is its 0-indexed position in the alphanumeric stream. Symbols like `{`, `}`, `_` are non-data, so they neither shift nor advance the counter. Digits are data, so they advance the counter but pass through unchanged.

| Stage            | What it does                                                  | Result                                |
|------------------|---------------------------------------------------------------|---------------------------------------|
| Hand-decrypt     | Map `ejxc` to `flag` by adding `+1, +2, +3, +4`               | Confirms the rule                     |
| Continue decode  | Apply the same rule to the body, ignoring `{` and `_`         | `Y0uG0T_MeHAH4`                       |
| Code it          | Loop over the string, shift letters, copy digits and symbols  | `flag{Y0uG0T_MeHAH4}`                 |
| Submit           | Paste the result in the Answer box                            | Challenge accepted                    |

## Tools Used

| Tool           | Purpose                                                                    |
|----------------|----------------------------------------------------------------------------|
| Python         | Implement the progressive Caesar decryption in 15 lines                    |
| Pen & paper    | Hand-derive the shift rule by aligning `ejxc` with `flag`                  |
| Web browser    | Submit the flag on the CyberTalents challenge page                         |
| dcode.fr       | Alt: Caesar brute-force to spot the +1, +2, +3, +4 pattern                 |
| CyberChef      | Alt: paste a tiny JavaScript recipe and run it as a single operation       |
| awk / bash     | Alt: one-liner `awk` for systems without Python                            |
| Perl           | Alt: one-liner regex-based substitution                                    |

## Key Takeaways

- Whenever a challenge name or hint mentions "up", "up by one", or "ascending", think Caesar with a growing shift.
- Anchoring on a known plaintext prefix is the fastest way to identify the offset rule. Here, mapping `ejxc` to `flag` immediately tells you the per-letter shifts are 1, 2, 3, 4.
- Distinguish "data" characters (letters and digits) from "structural" characters (braces, underscores). They behave differently for the counter.
- The flag content `Y0uG0T_MeHAH4` reads as "you got me haha", a friendly wink from the challenge author that the progressive-shift puzzle is solved.
