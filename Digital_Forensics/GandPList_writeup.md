# Challenge: G&P List

**Category:** Digital Forensics  
**Difficulty:** Basic  
**Points:** 25  
**Flag:** 877c1fa0445adaedc5365d9c139c5219  
**Platform:** CyberTalents 2017  

---

## Background Knowledge (Read This First!)

This is a beginner forensics warm-up. The trick is that the "file" is a **Microsoft Word `.docx`**, and a `.docx` is not really a single document - it is a **ZIP archive** that contains several XML files plus whatever extra files the author dropped in.

A `.docx` always starts with the bytes `PK\x03\x04` (the same magic as every ZIP). Anything you can put in a ZIP, you can hide in a `.docx` - images, executables, even a plain `Flag.txt`. The author of this challenge put a `Flag.txt` straight into the `.docx` zip. The flag inside is a 32-character hex string, which is the format of an **MD5 hash** - that is what the challenge wants as the answer.

To recover a file that is hiding inside a `.docx`, the simplest move is to treat the `.docx` as a ZIP and use either:
- `unzip <file.docx>` to dump everything
- `strings -n 8 <file.docx>` to print every printable run of 8+ characters - this is enough when the hidden file is small and the flag is a 32-char hex string

For this challenge the file is small (about 12 KB) and the flag is a single short string, so `strings` is the fastest path. No need to unzip, no need to open Word.

## What Happened Internally

1. **Download** the `.docx` from the CyberTalents S3 link. The file is 12,758 bytes, much smaller than a real document, which is a hint that the interesting content is small and easy to spot.
2. **Inspect** the first 8 bytes with `xxd`. We get `50 4B 03 04 14 00 00 00` - the ZIP local file header signature. So the file is a ZIP container (a `.docx` always is, by the OOXML spec).
3. **Run `strings -n 8`**. The default minimum length is 4; raising it to 8 kills most of the XML noise and leaves only the things the author dropped in on purpose. The output includes one very interesting line: `Flag.txt877c1fa0445adaedc5365d9c139c5219PK`.
4. **Notice the pattern**. Right next to the filename `Flag.txt` is a 32-character hex string, then `PK` - which is the start of the next ZIP local file header. The hex string is glued to the filename by accident of how `strings` joins printable runs across headers, but the message is clear: `Flag.txt` contains the MD5 `877c1fa0445adaedc5365d9c139c5219`.
5. **Confirm with grep** by piping `strings` into `grep -oE "[a-f0-9]{32}"`. The regex matches only a clean MD5-shaped run, so the noise from the file headers is gone. The answer falls out: `877c1fa0445adaedc5365d9c139c5219`.
6. **Submit** the MD5 to the CyberTalents form. The challenge accepts it as the answer.

## Tools Used

| Tool | Purpose |
|---|---|
| curl | Download the challenge file from the S3 URL |
| xxd | Confirm the `.docx` is really a ZIP (magic `PK\x03\x04`) |
| strings | Pull every printable run of 8+ characters out of the file |
| grep -oE | Keep only runs that look like a 32-char MD5 hash |
| unzip | Alternative path - extract the docx and read `Flag.txt` |
| python3 | Alternative path - raw byte scan plus `zipfile` for verification |
| nano | Edit the two small helper scripts |

## Key Takeaways

- **A `.docx` is a ZIP.** Always. If the file extension is `.docx` (or `.xlsx`, `.pptx`, `.jar`, `.apk`, `.epub`), the very first thing to do is `xxd -l 4` to see `PK\x03\x04`, then `unzip -l` to list the entries. Many "hidden in a Word file" challenges drop the flag into a sibling file inside the zip, and you can grab it without ever opening Word.
- **`strings -n 8` is the lazy version of unzip.** When the file is small and the flag is a hash, the `strings` + `grep -oE "[a-f0-9]{32}"` combo finds the answer in one line. The `-n 8` (or higher) is important: it filters out the XML tag soup and leaves only the payloads.
- **Glued runs are normal.** A `.docx` has no spaces between the filename and the next header, so `strings` will print `Flag.txt877c1fa...` as one line. That is not corruption - it is just how printable runs cross a header boundary. Look at the words on each side of the glued run to spot the filename and the next header (`PK` in this case).
- **When the answer is an MD5, the answer is the MD5.** This challenge says "Submission in MD5", which is a format instruction, not a hint that you need to crack the hash. Paste the 32-char hex string straight in. Do not waste time rainbow-tabling `877c1fa0445adaedc5365d9c139c5219` - it is the flag, not a hash of the flag.

The flag `877c1fa0445adaedc5365d9c139c5219` is itself an MD5 hash. The wordplay is in the challenge text: "Submission in MD5". The flag is the hash that is hiding inside the document - we did not have to compute or crack anything, we just had to read it out. The attacker hid a 32-character string in plain sight inside a `.docx`, knowing most beginners would right-click the file in Word instead of running `strings` on the raw bytes.

## Step-by-step Solution

Download the file from the CyberTalents S3 link into a working directory:

![Terminal session showing the solve](assets/GandPList/session.png)

![Terminal session showing the solve](assets/GandPList/session.png)

```
┌──(zham㉿kali)-[~]
└─$ mkdir -p gp-list && cd gp-list

┌──(zham㉿kali)-[~/gp-list]
└─$ curl -L -o "G&P+lists.docx" "https://dr-hubchallenges.s3.us-west-2.amazonaws.com/Forensics/G%26P+lists.docx"

┌──(zham㉿kali)-[~/gp-list]
└─$ ls -la
-rw-r--r-- 1 zham zham 12758 Sep  2 12:00 'G&P+lists.docx'
```

Confirm the magic bytes - it should start with `PK`, the ZIP signature:

```
┌──(zham㉿kali)-[~/gp-list]
└─$ xxd -l 8 "G&P+lists.docx"
00000000: 504b 0304 1400 0000                           PK......
```

That `PK\x03\x04` confirms this is a ZIP file (a `.docx` is a ZIP under the hood).

Run `strings` with a minimum length of 8 and grep for anything that looks like an MD5 (`[a-f0-9]{32}`):

```
┌──(zham㉿kali)-[~/gp-list]
└─$ strings -n 8 "G&P+lists.docx" | grep -oE "[a-f0-9]{32}"
877c1fa0445adaedc5365d9c139c5219
```

That is the flag. The challenge says "Submission in MD5", so we paste `877c1fa0445adaedc5365d9c139c5219` straight into the Answer box and submit.

### Alternative solve 1: full unzip

If you prefer the slow and explicit path, unzip the docx and read `Flag.txt` directly. Open nano to write a tiny shell loop:

```
┌──(zham㉿kali)-[~/gp-list]
└─$ nano solve.sh
```

Paste, then save with Ctrl+O, Enter and exit with Ctrl+X:

```bash
#!/usr/bin/env bash
set -e
F="G&P+lists.docx"
D=out
rm -rf "$D" && mkdir -p "$D"
unzip -o "$F" -d "$D" >/dev/null
cat "$D/Flag.txt"
```

Run it:

```
┌──(zham㉿kali)-[~/gp-list]
└─$ bash solve.sh
877c1fa0445adaedc5365d9c139c5219
```

Same answer.

### Alternative solve 2: Python one-liner

If you do not have `strings` or `unzip` handy (for example on a locked-down Windows box), Python works too. Open nano:

```
┌──(zham㉿kali)-[~/gp-list]
└─$ nano hunt.py
```

Paste, then save with Ctrl+O, Enter and exit with Ctrl+X:

```python
import re
import sys
import zipfile

path = sys.argv[1]
data = open(path, "rb").read()

# Path A: scan printable runs for an MD5
for m in re.finditer(rb"[a-f0-9]{32}", data):
    print(m.group().decode())

# Path B: if the docx contains Flag.txt, also dump it
try:
    with zipfile.ZipFile(path) as z:
        if "Flag.txt" in z.namelist():
            print(z.read("Flag.txt").decode().strip())
except zipfile.BadZipFile:
    pass
```

Run it:

```
┌──(zham㉿kali)-[~/gp-list]
└─$ python3 hunt.py "G&P+lists.docx"
877c1fa0445adaedc5365d9c139c5219
877c1fa0445adaedc5365d9c139c5219
```

It prints the same MD5 twice - once from the raw byte scan, once from the `Flag.txt` inside the zip.
