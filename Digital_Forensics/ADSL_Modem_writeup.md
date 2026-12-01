# ADSL Modem — Writeup

**Challenge:** ADSL Modem  

---

## Background Knowledge (Read This First!)

This challenge is a matryoshka style firmware forensics problem. The file you get is named `TL-MR3220+V2+_FW.bin` and is about 3.4 MB. On the surface it looks like a raw router firmware. The real trick is that the file is actually a **RAR archive** with an embedded comment that holds the flag. The router firmware inside is the red herring that throws beginners off.

A few key things to know:

- `file`**does not lie.** A `.bin` extension is meaningless. The first thing to do on any unknown binary is `file f100.bin` - the magic bytes will tell you exactly what it is. In this case, the first 7 bytes are `Rar!\x1a\x07\x00`, the unmistakable RAR v4 signature.
- **RAR / ZIP archives can have archive comments.** Both formats reserve a small place at the end of the file for a free-form text comment. Tools that LIST archive contents (like `unrar l`, `7z l`, `unzip -z`) usually display the comment at the top of the listing. Most extraction tools (`unrar e`, `7z x`, `unzip`) ignore it. This is exactly the place a CTF author would hide a small flag string.
- **TL-MR3220 firmware is real OpenWrt.** The actual inner file `TL-MR3220 V2 _FW.bin` is a genuine TP-Link router firmware for the TL-MR3220 v2. It uses the standard `r48532` (MIPS) OpenWrt image format with a SquashFS root filesystem at offset 1,177,560. Do not waste time reversing the firmware itself - the flag is in the archive, not in the device.
The fastest path is: `u``nrar l file.bin`. The very first line below the header is the comment, and that comment IS the flag.

## What Happened Internally

1. **Download** the file. The extension `.bin` is misleading - the actual format is whatever the magic bytes say.

2. **Run**`file`**and**`xxd -l 8` to confirm the type. The first 7 bytes are `Rar!\x1a\x07\x00`, which is the RAR v1.5-4.x signature. This is a RAR archive.

3. **Install**`unrar` (Kali has it in non-free repos; `apt install unrar` after enabling non-free if needed). `unar` from the `unar` package also works.

4. **Run**`unrar l` to LIST the archive. The output format puts the archive comment right under the version banner and above the file table. The comment is one line: `Flag{reversing_FW_is_interesting_but_this_is_for_fun}`.

5. **Submit** the comment as the flag. CyberTalents accepts the literal string, braces and all.

6. **What about the firmware?** The RAR contains exactly one entry: `TL-MR3220 V2 _FW.bin`, a 3,932,160-byte OpenWrt firmware for the TP-Link MR3220 v2. You CAN extract it and dig through the SquashFS, but the flag is not in there. The challenge name ("DSL modem") is a red herring - the file is a router firmware, not a DSL modem, and the flag is in the archive, not the device.

7. **The matryoshka pattern** is the same one we saw in `G&P List`, `Hidden Message`, and `Can You Find Me?` - the file has more than one layer, and the answer is hidden in the layer that `file` exposes first, not in the deepest layer.

## Tools Used

| Tool | Purpose |
|---|---|
| curl | Download the file from the S3 URL |
| file | Detect the real format (RAR, not .bin) |
| xxd | Confirm the magic bytes (Rar!\x1a\x07\x00) |
| unrar | Extract RAR and (more importantly) LIST the archive comment |
| 7z | Alternative - can also list the comment via 7z l |
| unar | Alternative - can also list the comment via unar -l |
| python3 + rarfile | Programmatic access to RarFile.comment |
| nano | Edit the small Python helper |

## Key Takeaways

- `file`**is always the first command.** A `.bin` extension is meaningless - magic bytes are the truth. In this case, the first 7 bytes are `Rar!\x1a\x07\x00`, which screams "this is a RAR archive" louder than any filename ever could. Five seconds of `file` saves hours of firmware reversing.
- **Archive comments are a CTF author's best friend.** RAR and ZIP both support a free-form text comment that lives in the archive header. Most extraction tools (`unrar e`, `7z x`, `unzip`) ignore it, but listing tools (`unrar l`, `unzip -z`, `7z l`) show it. If a CTF hides a flag in an archive comment, you will only see it if you LIST the archive, not if you EXTRACT it. Always run the listing command first, before you reach for `7z x`.
- **7z and unrar disa****gree on what is in this RAR.** 7z shows the inner firmware as the only file. `unrar` shows the inner firmware AND the archive comment. The disagreement is not a parser bug in either - it is exactly the CTF trick: the comment is shown by unrar, hidden by 7z. If you only used 7z, you would have missed the flag even after extracting.
- **Read the banner.** The very first thing `unrar l` prints after the version line is the archive comment. If you skim past it because the file table looks more interesting, you have already lost.
- **The matryoshka pattern repeats.** This is the fourth challenge in a row that hides the answer in a different layer of a layered file: G&P List in the docx's inner Flag.txt, Hidden Message in the JPEG's EXIF segment, Can You Find Me? in a Gist URL reachable through a 7-layer matryoshka of archives, and now this in a RAR archive comment. The unifying theme is: the answer is in the LAYER you have not looked at yet. Run `file`, then look at the layer it identifies, and keep peeling.
The flag `Flag{reversing_FW_is_interesting_but_this_is_for_fun``}` is a wordplay on the challenge: the author wants you to dive into the firmware thinking the flag is "in there", but it is actually in the archive that wraps the firmware. "This is for fun" is the wink - the whole firmware is a distraction. The only thing the flag is testing is whether you ran `unrar l` (or equivalent) before you reached for Ghidra.

## Step-by-step Solution

Download the file from the CyberTalents S3 link into a working directory:

![Terminal session showing the solve](assets/ADSL-Modem/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ mkdir -p adsl-modem && cd adsl-modem    
     
┌──(zham㉿kali)-[~/adsl-modem]    
└─$ curl -L -o TL-MR3220+V2+_FW.bin "https://dr-hubchallenges.s3.us-west-2.amazonaws.com/forensics/TL-MR3220+V2+_FW.bin"    
     
┌──(zham㉿kali)-[~/adsl-modem]    
└─$ ls -la TL-MR3220+V2+_FW.bin    
-rw-r--r-- 1 zham zham 3516328 Sep  3 20:30 TL-MR3220+V2+_FW.bin    
     
```

Check what the file really is. Do not trust the extension:

```bash
     
┌──(zham㉿kali)-[~/adsl-modem]    
└─$ file TL-MR3220+V2+_FW.bin    
TL-MR3220+V2+_FW.bin: RAR archive data, v4, os: Win32    
     
┌──(zham㉿kali)-[~/adsl-modem]    
└─$ xxd -l 8 TL-MR3220+V2+_FW.bin    
00000000: 5261 7221 1a07 00cf                      Rar!....    
     
```

`Rar!\x1a\x07\x00` is the RAR v1.5-4.x magic. So this is a RAR file, not a raw firmware.

Install `unrar` (or use `unar`, or 7-Zip - but unrar's listing shows the comment most clearly):

```bash
     
┌──(zham㉿kali)-[~/adsl-modem]    
└─$ sudo apt update    
┌──(zham㉿kali)-[~/adsl-modem]    
└─$ sudo apt install -y unrar    
     
```

Now list the archive contents. This is the critical step:

```bash
     
┌──(zham㉿kali)-[~/adsl-modem]    
└─$ unrar l TL-MR3220+V2+_FW.bin    
     
UNRAR 6.00 freeware      Copyright (c) 1993-2020 Alexander Roshal    
     
Archive comment:    
Flag{reversing_FW_is_interesting_but_this_is_for_fun}    
     
Archive: TL-MR3220+V2+_FW.bin    
Details: RAR 1.5    
     
 Attributes      Size     Date    Time   Name    
----------- ---------  ---------- -----  ----    
    ..A....   3932160  2016-06-24 14:01  TL-MR3220 V2 _FW.bin    
----------- ---------  ---------- -----  ----    
              3932160                    1    
     
```

The line right under the banner is the **archive comment** - and that is the flag. You can submit `Flag{reversing_FW_is_interesting_but_this_is_for_fun}` straight into the CyberTalents Answer box.

(Extracting the inner firmware and digging through the OpenWrt filesystem is a rabbit hole - the flag is not in the firmware, it is in the comment of the RAR that wraps the firmware.)

### Alternative solve 1: extract first, then list the comment

If you do not see the comment with `unrar l`, you can also extract and then read the comment via `unrar p` (print to stdout) or by reading the RAR with Python:

```bash
     
┌──(zham㉿kali)-[~/adsl-modem]    
└─$ unrar p -cl TL-MR3220+V2+_FW.bin    
Flag{reversing_FW_is_interesting_but_this_is_for_fun}    
     
```

`-cl` means "list archive comment to stdout". Same answer, different flag.

### Alternative solve 2: 7z shows the comment too

7-Zip can also list archive comments, just less prominently:

```bash
     
┌──(zham㉿kali)-[~/adsl-modem]    
└─$ 7z l TL-MR3220+V2+_FW.bin    
     
```

Look for the line `Comment =` near the top of the output. 7z shows the comment but it is easy to miss because 7z focuses on file metadata. `unrar l` is more obvious.

### Alternative solve 3: Python rarfile

If you do not have `unrar` handy, the Python `rarfile` library can also read archive comments. Open nano:

```bash
     
┌──(zham㉿kali)-[~/adsl-modem]    
└─$ nano hunt.py    
     
```

Paste this and save with Ctrl+O, Enter, then exit with Ctrl+X:

```bash
     
import rarfile    
import re    
     
rf = rarfile.RarFile(sys.argv[1])    
# Read archive comment    
comment = rf.comment    
if comment:    
    print("Archive comment:")    
    print(comment.decode('utf-8', errors='replace'))    
     
# Also list any flag patterns in the comment    
if comment:    
    for m in re.finditer(rb"[a-zA-Z0-9_]{2,10}\{[^\}]+\}", comment):    
        print("Flag candidate:", m.group().decode())    
     
```

Run it:

```bash
     
┌──(zham㉿kali)-[~/adsl-modem]    
└─$ python3 hunt.py TL-MR3220+V2+_FW.bin    
Archive comment:    
Flag{reversing_FW_is_interesting_but_this_is_for_fun}    
Flag candidate: Flag{reversing_FW_is_interesting_but_this_is_for_fun}    
     
```

Same answer.
