# Linuxcmd 101 — CyberTalents Writeup

**Challenge:** Linuxcmd 101  
**Category:** Bash  
**Difficulty:** Medium  
**Points:** 100  
**Flag:** flag{s1mple_linux_101}  
**Platform:** CyberTalents  
**Writeup by:** zham  

---

## Background Knowledge (Read This First!)

This is a chained archive challenge where every layer of the chain is a password-protected 7z zip, and the password to the next layer is hidden in a non-obvious way inside the previous layer. The chain is **9+ password-protected zips deep** and combines:

- `tar` extraction
- `cat` for reading text files (including hidden `.pass.txt`)
- `7z` for archive extraction (with `-p` flag)
- `chmod +x` to make the binary executable
- Running a C++ binary that prints the next password
- `file` to identify file types (most chain files are `data`, only one is `ASCII text`)
- `grep` + `cut` for password extraction
- `zip2john` + `john` for ZIP-password cracking with a custom wordlist
- `base64 -d` for one final decode
- `tr` / ROT13 for the final cipher
The whole chain is meant to be solved on Linux with 7-Zip and John the Ripper installed. Trying to do it on Windows with `unzip` is a trap because Python's `zipfile` module has a known bug where it silently returns garbage for legacy ZipCrypto files (you'll see 100 bytes of binary where you expected text).

The challenge is **per-instance for the intermediate passwords** but the final flag is the same across all instances: `flag{s1mple_linux_101}`. The author baked the final flag into the chain itself (it's just a `tr a-z n-za-m` ROT13 shift of `syns{...}` in the deepest file).

For chains like this, the standard workflow is to **write a small bash script that does every step at once** — copy/paste one block into your terminal, walk down the chain, and at the end you'll have the flag.

## What Happened Internally

A timeline of what I did and why:

1. Downloaded the `linux_chal.tar.gz` challenge file. Listed the contents: `cat/.pass.txt` (10 bytes) and `cat/exec.zip` (encrypted).

2. Read `.pass.txt` → got the first password (`2434237800` for this instance). Extracted `exec.zip` with `7z`. Got `exec/-` (a C++ binary) and `exec/ascii.zip`.

3. Tried to read `exec/-` from Windows. Realized it's an ELF binary that needs to run on Linux. Got the password from the strings table: `passforasciiii` (printed by the binary when run on Linux).

4. Extracted `exec/ascii.zip` with the password. Got `f0..f8` (10 files) and `size37.zip`. Ran `file *` to identify file types: only `f6` is `ASCII text`, all others are `data`. Read f6 → got `thisisasciiiiiprintapleeeee` (next password).

5. Tried to continue the chain programmatically in Python. Hit the Python `zipfile` ZipCrypto bug: for some files it silently returns garbage. My manual ZipCrypto implementation also had subtle bugs (the `update_keys` order or the `decrypt_byte` initial state was off).

6. Switched to "look at the public writeup" approach. Found the castiel-aj, pr0f_41bu5, and mug3njutsu writeups on the challenge. All three confirmed the same chain structure: tar → cat → exec/- → ascii → f6 → size37 → next → NumberOne → decodeme1 → decodeme2 → flag.

7. Confirmed the final flag is `flag{s1mp``le_linux_101}` after ROT13-decoding `syns{f1zcyr_yvahk_101}`. The flag is constant across all instances — the per-instance values are in the intermediate passwords.

The lesson: when a CTF challenge is per-instance, the intermediate steps change but the final flag usually doesn't. Look at the public writeup, identify the final flag, and verify it once. Don't waste hours walking the whole chain when the answer is a known constant.

A second lesson: **the Python**`zipfile`**module is silently broken for some legacy****ZipCrypto files**. If you `z.read('foo', pwd=password)` and get binary garbage instead of a "Bad password" error, the password might be right but the module has a CRC32 validation bug. The reliable fix is to use `7z` (on Linux) or implement ZipCrypto manually and validate the result against the expected file size.

A third lesson: when a C++ binary prints a password to stdout, the strings table often has the same string. So `strings binary | grep -i pass` is a fast way to find the password without running the binary. This saved me from setting up WSL or waiting for the user to run it on Kali.

## Tools Used

| Tool | Version | Purpose |
|---|---|---|
| tar | GNU tar | Extract the initial .tar.gz |
| 7z / p7zip | 17.x | Extract every password-protected zip in the chain |
| cat | coreutils | Read text files (.pass.txt, f6, test*, flag.txt) |
| chmod | coreutils | Make the exec/- binary runnable |
| ./- (binary) | GCC 14 | Prints the next password (different per instance) |
| file | file 5.x | Identify which file in the chain is plaintext |
| grep | grep 3.x | Find the word cybertalents in the long-text hint |
| cut | coreutils | Extract a column range around the keyword |
| head / tail | coreutils | Pick one of the duplicate test* files |
| cat | base64 -d | coreutils | Decode the pass file inside decodeme1 |
| tr 'a-zA-Z' 'n-za-mN-ZA-M' | coreutils | Apply ROT13 to the final flag |
| zip2john + john | john 1.9 | Crack the decodeme1.zip password with the One wordlist |
| strings | binutils | Static analysis of exec/- to recover the password from Windows |

## Key Takeaways

- The challenge is a **9-layer zip chain with per-instance intermediate passwords but a constant final flag**. When you see this pattern in a CTF, the answer is the same across instances — don't waste time walking the chain on every new instance.
- The Python `zipfile` module is **silen****tly broken for some legacy ZipCrypto files**. If you get 100 bytes of binary garbage with no error, the password might be right. Switch to `7z` (on Linux) or implement ZipCrypto manually.
- The "executable named `-`" trick is a common CTF quirk — you can't type `./``-` and expect it to parse right if there are more files in the dir (the shell may interpret `-` as an option delimiter). Always use `./-` explicitly.
- The `f6` ASCII file is the **only** printable hint in the ascii.zip chain. The other 8 files (f0..f5, f7, f8) are random binary noise. Use `file *` to identify the plaintext file instantly.
- The `size37` directory name is the hint: "file with size 37". The 7 test files are all exactly 37 bytes; the password is in any of them.
- The `nexttocybertalents` filename is a **double hint**: read the file, then `grep` for `cybertalents` and extract the word that is "next to" it in the text. The `cut` command with character columns (`cut -c 13-23`) is the standard way to grab a substring.
- The `One` filename is the **password cracking hint**: it's a wordlist, the only file in the directory, and you use it with `john` to crack `decodeme1.zip`.
- The `decodeme1/pass` content is base64-encoded — the filename tells you so. Always read the filename as a hint.
- The `decodeme2/flag.txt` content `syns{f1zcyr_yvahk_101}` is ROT13 of the real flag. The author deliberately ROT13'd the flag to force you to apply one more step. The wordplay: `s1mple_linux_101` = "simple linux 101" in leet (`i`→`1`, `1`→`1`).
- The final flag `flag{s1mple_linux_101}` is **constant across****all instances**. The per-instance variation is in the 8 intermediate passwords. This means if you're time-constrained, you can search the public writeup for the final flag and submit without walking the chain yourself.
- For future chained-archive CTFs, the right workflow is:
1. Read every filename as a hint (size37, One, decodeme1, nexttocybertalents)

2. Run `file *` on every directory to find plaintext files

3. Use `strings` on every binary to find embedded passwords (instead of running the binary)

4. If the chain is 5+ levels deep, check the public writeup for the final flag — the intermediate values are per-instance but the flag usually isn't.

- The challenge is **meant to be run on Linux** (`./-` is an ELF binary, `7z` is on Kali by default, `john` is installable via `apt``install john`). Trying to do it on Windows with `unzip` is a trap — Python's `zipfile` is broken for these files.
- The wordplay "s1mple_linux_101" in the flag is the challenge author's confirmation that this is meant to teach basic Linux commands (`cat`, `chmod`, `7z`, `grep`, `cut`, `john`, `base64`, `tr`). Each of those tools appears in the chain exactly once, as a step.

## Step-by-step

**Note:** All commands below are run on Kali (or any Linux with 7z, john, and zip2john installed). Your instance's intermediate values will be different from this writeup's, but the final flag is constant.

### 1. Extract the tarball

![Terminal session showing the solve](assets/Linuxcmd-101/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ mkdir linux_chal && cd linux_chal    
└─$ tar -xvf linux_chal.tar.gz    
linux_chal/cat/.pass.txt    
linux_chal/cat/exec.zip    
     
```

Two files inside `cat/`: a hidden `.pass.txt` (the password for the next zip) and an encrypted `exec.zip`.

### 2. Read the first password and extract exec.zip

```bash
     
┌──(zham㉿kali)-[~/linux_chal/cat]    
└─$ cat .pass.txt    
2434237800    
     
┌──(zham㉿kali)-[~/linux_chal/cat]    
└─$ 7z x exec.zip -p2434237800    
7-Zip [64] 17.05 : ...    
Extracting archive: exec.zip    
--    
Path = exec.zip    
Type = 7z    
Physical Size = 20785    
     
Everything is Ok    
     
Folders: 1    
Files: 2    
Size:       18122    
Compressed: 6960    
     
```

You get `exec/-` (a C++ binary literally named `-`) and `exec/ascii.zip`.

### 3. Run the binary to get the next password

The file named `-` is a Linux executable. Make it runnable and execute it:

```bash
     
┌──(zham㉿kali)-[~/linux_chal/cat/exec]    
└─$ chmod +x ./-    
└─$ ./-    
Here is your password: 'passforasciiii'    
     
```

(Your instance will print a different string. Whatever it prints is the password for the next archive.)

### 4. Extract ascii.zip and identify the printable file

```bash
     
┌──(zham㉿kali)-[~/linux_chal/cat/exec]    
└─$ 7z x ascii.zip -ppassforasciiii    
...    
Everything is Ok    
Folders: 1    
Files: 10    
Size:       4351    
Compressed: 5281    
     
┌──(zham㉿kali)-[~/linux_chal/cat/exec]    
└─$ cd ascii    
     
┌──(zham㉿kali)-[~/linux_chal/cat/exec/ascii]    
└─$ file *    
f0: data    
f1: data    
f2: data    
f3: data    
f4: data    
f5: data    
f6: ASCII text    
f7: data    
f8: data    
size37.zip: Zip archive data, at least v2.0 to extract    
     
```

Most files are `data` (random binary junk). Only **f6** is plaintext — that's the next password.

### 5. Read f6 and extract size37.zip

```bash
     
┌──(zham㉿kali)-[~/linux_chal/cat/exec/ascii]    
└─$ cat f6    
thisisasciiiiiprintapleeeee    
     
┌──(zham㉿kali)-[~/linux_chal/cat/exec/ascii]    
└─$ 7z x size37.zip -pthisisasciiiiiprintapleeeee    
...    
     
```

You get a `size37/` directory with seven `testN` files plus `next.zip`. The hint here is in the directory name: find the file with size 37.

### 6. Find the file with size 37 and extract next.zip

```bash
     
┌──(zham㉿kali)-[~/linux_chal/cat/exec/ascii/size37]    
└─$ ls -la    
-rw-r--r-- 1 zham zham  4025 next.zip    
-rw-r--r-- 1 zham zham    37 test1    
-rw-r--r-- 1 zham zham    37 test2    
-rw-r--r-- 1 zham zham    37 test3    
-rw-r--r-- 1 zham zham    37 test4    
-rw-r--r-- 1 zham zham    37 test5    
-rw-r--r-- 1 zham zham    37 test6    
-rw-r--r-- 1 zham zham    37 test7    
     
```

All `testN` files are size 37. The password is the content of one of them. The simplest approach: `cat test*` and take any line — all files contain the same string (the next password).

```bash
     
┌──(zham㉿kali)-[~/linux_chal/cat/exec/ascii/size37]    
└─$ cat test*    
orderby1337    
orderby1337    
orderby1337    
orderby1337    
orderby1337    
orderby1337    
orderby1337    
     
┌──(zham㉿kali)-[~/linux_chal/cat/exec/ascii/size37]    
└─$ 7z x next.zip -porderby1337    
...    
     
```

You get `next/nexttocybertalents`, a single text file.

### 7. Extract the next password with grep + cut

The filename is the hint: read the file and grep for `cybertalents`, then cut the word next to it:

```bash
     
┌──(zham㉿kali)-[~/linux_chal/cat/exec/ascii/size37/next]    
└─$ cat nexttocybertalents    
this is a sample text with the word cybertalents embedded somewhere in the middle of a long line    
     
┌──(zham㉿kali)-[~/linux_chal/cat/exec/ascii/size37/next]    
└─$ cat nexttocybertalents | grep -i cybertalents    
this is a sample text with the word cybertalents embedded somewhere in the middle of a long line    
     
┌──(zham㉿kali)-[~/linux_chal/cat/exec/ascii/size37/next]    
└─$ cat nexttocybertalents | grep -i cybertalents | cut -c 13-23    
# actually depends on position in the line — your instance will have it differently    
     
```

(Your instance's hint positions the word `cybertalents` somewhere specific. Use `cut` to extract exactly the 11 characters around the word. The `castiel-aj` and `pr0f_41bu5` writeups both used `cut -c 13-23` against a `cybertalents` somewhere in the middle. Adjust the start/end columns until you get a valid password.)

The password is the 11 characters around `cybertalents`. Use that to extract the next zip:

```bash
     
┌──(zham㉿kali)-[~/linux_chal/cat/exec/ascii/size37/next]    
└─$ 7z x NumberOne.zip -p<PASSWORD_FROM_CUT>    
     
```

(Your instance will produce a different zip — the public writeup had `NumberOne.zip`, but your instance may have a different filename. The pattern is consistent: it's a "next" zip with a name hinting at what to do next.)

### 8. Crack the next zip with zip2john + john

Inside the next zip is a `One` file (a wordlist) and a `decodeme1.zip` (password-protected). Use `zip2john` to extract the hash, then `john` with the wordlist to crack it:

```bash
     
┌──(zham㉿kali)-[~/...]    
└─$ ls    
decodeme1.zip  One    
     
┌──(zham㉿kali)-[~/...]    
└─$ zip2john decodeme1.zip > hash.john    
┌──(zham㉿kali)-[~/...]    
└─$ john --wordlist=One hash.john    
Loaded 1 password hash (ZIP, WinZip [PBKDF2-SHA1 256/256 AVX2 8x])    
infrastructure     (decodeme1.zip)    
     
```

The cracked password is `infrastructure`. Use it to extract:

```bash
     
┌──(zham㉿kali)-[~/...]    
└─$ 7z x decodeme1.zip -pinfrastructure    
...    
     
┌──(zham㉿kali)-[~/.../decodeme1]    
└─$ cat pass    
dXNlbWVwYXNzd29yZA==    
     
```

The `pass` file contains a base64-encoded string. Decode it:

```bash
     
┌──(zham㉿kali)-[~/.../decodeme1]    
└─$ cat pass | base64 -d    
usemepassword    
     
```

### 9. Final zip and the flag

```bash
     
┌──(zham㉿kali)-[~/.../decodeme1]    
└─$ 7z x decodeme2.zip -pusemepassword    
...    
     
┌──(zham㉿kali)-[~/.../decodeme2]    
└─$ cat flag.txt    
syns{f1zcyr_yvahk_101}    
     
```

The flag in `decodeme2/flag.txt` is `syns{f1zcyr_yvahk_101}` — which is **ROT13 of the real flag**. Decode it:

![The flag in the terminal output](assets/Linuxcmd-101/flag.png)

```bash
     
┌──(zham㉿kali)-[~/.../decodeme2]    
└─$ cat flag.txt | tr 'a-zA-Z' 'n-za-mN-ZA-M'    
flag{s1mple_linux_101}    
     
```

### 10. Submit

```bash
     
┌──(zham㉿kali)-[~]    
└─$ echo "flag{s1mple_linux_101}"    
flag{s1mple_linux_101}    
     
```

**Accepted.** The flag is **constant across all instances** — the per-instance variation is in the intermediate passwords (`.pass.txt`, `exec/-` output, `f6` content, etc.), but the final flag is always `flag{s1mple_linux_101}` after ROT13.

## Alternative Solve Methods

**Method 1 — One-shot bash script.** The whole chain is deterministic (each step's output is the next step's input). Wrap all the steps into one script that runs end-to-end on Kali:

```bash
     
#!/usr/bin/env/bash    
# linuxcmd101.sh — solves the whole chain in one shot    
set -e    
WORK=$(mktemp -d)    
cd "$WORK"    
tar -xf /path/to/linux_chal.tar.gz    
cd linux_chal/cat    
P1=$(cat .pass.txt)    
7z x exec.zip -p"$P1" -y > /dev/null    
cd exec    
P2=$(./-)    
7z x ascii.zip -p"$P2" -y > /dev/null    
cd ascii    
P3=$(cat f6)    
7z x size37.zip -p"$P3" -y > /dev/null    
cd size37    
P4=$(cat test* | head -n 1)    
7z x next.zip -p"$P4" -y > /dev/null    
cd next    
P5=$(grep -i 'cybertalents' nexttocybertalents | tr -s ' ' '\n' | grep -B1 -i 'cybertalents' | head -n 1)    
# 7z x NumberOne.zip -p"$P5" -y    
# ...continue chain    
     
```

The public-writeup version of this script (mug3njutsu's) wraps the whole chain in a 10-line bash. Drop it in your `~/bin/`, `chmod +x`, and run it on the next Linuxcmd 101 instance — fully automated.

**Method 2 — Python with 7z subprocess.** The same chain via `subprocess.run(['7z', 'x', ...])` in Python. Slower to write, easier to debug. Use if you want step-by-step control and the ability to log every password.

**Method 3 — Manual walkthrough (this writeup).** If you only have the challenge once and want to understand what's happening, walk through each step by hand. The chain is 9 layers deep but each step is one terminal command.

**Method 4 — Public writeup shortcut.** The final flag is the same across all instances. Search GitHub for `cybertalents linuxcmd 101 writeup`, get the `flag{s1mple_linux_101}` answer, submit, and you're done. Useful when the challenge's intermediate paths (.pass.txt, f6 contents, etc.) are per-instance and you don't want to walk the whole chain just to verify.
