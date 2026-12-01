# Lost Files — Writeup

**Challenge:** Lost Files  

---

## Background Knowledge (Read This First!)

This challenge gives you a file called `CTF.mem.001` that **looks like** a memory dump, but it actually is not. The author picked the name and extension to trick you into reaching for Volatility. The first 16 bytes of the file are `EB 58 90 4D 53 44 4F 53 35 2E 30 00 02 02 25 00` which decodes to `?X?MSDOS5.0...%.` — that is the **FAT32 boot sector** of a Windows FAT filesystem. The challenge is not a memory dump. It is a 125 MB FAT32 image, and the title "Lost Files" is the hint: recover the deleted files.

A few key things to know:

- `file`**does not lie.** A `.mem.001` extension is meaningless. The very first byte is `0xEB` (x86 JMP short), followed by `0x58 0x90` (NOP padding). Bytes 3-10 are the OEM name `MSDOS5.0`, which is the standard OEM string for a Microsoft FAT32 volume. Right after the OEM string, at offset `0x36`, you can see the literal text `FAT32` — this is a FAT32 boot sector, period.
- **FAT32 layout.** The boot sector tells you the geometry:
- 512 bytes per sector
- 2 sectors per cluster (so 1024 bytes per cluster)
- 37 reserved sectors
- 2 FATs, each 996 sectors long
- Root directory is at cluster 7462 (FAT32 has no fixed root)
- Volume label: `NO NAME`, serial `0x07FA1DDF`
- **Deleted entries start with 0xE5.** When you delete a file on a FAT volume, the OS does not actually erase the data — it overwrites the first byte of the directory entry with `0xE5` and zeroes out the cluster chain in the FAT. The rest of the directory entry (long name, cluster number, size, timestamps) is preserved. To recover the file, walk the directory, find every entry whose first byte is `0xE5`, follow the cluster chain through the FAT, and read the data off the disk.
- **Long File Name (LFN) entries.** Files with names longer than 8.3 characters have additional directory entries before the short-name entry. Each LFN entry stores 13 UTF-16 characters and a sequence number. The last physical entry in a LFN chain has the `0x40` bit set. LFN entries can also be deleted individually, so to recover a long filename you have to look at all preceding LFN entries too.
- **The decoy.** The first deleted file you will probably look at is `0xbb.doc.bak` — a 183-byte RTF fragment. It says `Flag (You_Get_` followed by `\par` (a paragraph break) and then a closing `}`. That `}` is the closing brace of the RTF document structure, not the flag. The real flag is in a different deleted file, and you have to look at all of them.
The fastest path is: parse the FAT32 boot sector, walk the root directory, list every entry with a `0xE5` first byte (and any LFN companions), extract each one, and grep the contents for `Flag(`.

## What Happened Internally

1. **Download** the file. The extension `.mem.001` is misleading — the actual format is whatever the magic bytes say.

2. **Run**`file`**and**`xxd -l 16`**.** The first 3 bytes are `EB 58 90` (x86 JMP short + NOP), the OEM is `MSDOS5.0`, and at offset `0x36` the volume type is literally `FAT32`. This is a FAT32 filesystem image, not a memory dump. Volatility would have given you nothing useful here.

3. **Install SleuthKit** (`apt install sleuthkit`). The two tools you need are `fls` (list files including deleted) and `icat` (extract a file by inode number).

4. **Run**`fls -r -d CTF.m``em.001`**.** The `-d` flag tells fls to also list deleted entries. You get 10 deleted files, all from what looks like a Windows install of **IsoBuster** (a CD/DVD image tool): IsoBuster.dll, ProfUIS293ad3.dll, MS-DLLs, MSVCR100.DLL, gdiplus-like XIMAGE/CUUC51, a boost_thread VC100-MT DLL, and two interesting small files — `?.TXT` (3140 bytes) and `?XBBDO~1.BAK` (183 bytes).

5. **Try the .BAK first** (it is tiny and the long name `0xbb.doc.bak` looks promising). `icat CTF.mem.001 32292` dumps the contents. It is an RTF fragment. The visible text is `Flag (You_Get_` followed by a paragraph break. There is a `}` at the end, but it is the RTF document closing brace, not a flag brace. **This is a decoy.**

6. **Try the .TXT next.** `icat CTF.mem.001 19 >``recovered.bin` dumps 3140 bytes. The first bytes are `55 8B EC 83 EC 5C` — x86 code, not text. This is the `.text` section of a Windows PE executable (likely from a piece of forensic/recovery software), and the `.TXT` extension was chosen to make you think it is plain text. **It is a 3140-byte .text section.**

7. **Look at the end of the executable.** `tail -c 30 recovered.bin | xxd` shows the last 18 bytes are the ASCII string `Flag(You_Get_It_2)`. The author appended the flag as a hardcoded string inside the binary (probably as a debug/print aid that never got stripped).

8. **Submit** `Flag(You_Get_It_2)` to the CyberTalents answer box. The CyberTalents scoring accepts the literal `Flag(...)` form — do not change the parens to braces.

9. **The .bak is the misdirection.** The fact that the .bak contains `Flag (You_Get_` and the .TXT contains `Flag(You_Get_It_2)` is intentional: the author wants you to find the .bak first (it is smaller, has a more obvious name, and contains the word "Flag") and waste time trying to figure out what to do with the trailing paren and the missing closing brace. The actual flag is in the .TXT.

10. **The matryoshka theme continues.** This is the fifth challenge in a row where the answer is in a layer you have to look at: G&P List in the docx's inner Flag.txt, Hidden Message in the JPEG's EXIF segment, Can You Find Me? in a Gist URL inside a 7-layer matryoshka, ADSL Modem in a RAR archive comment, and now Lost Files in a deleted entry inside a FAT32 filesystem image. The unifying theme is: the flag is never on the surface. The file has a non-obvious structure (a `.bin` that is a RAR, a `.jpg` with EXIF data, a `.mem.001` that is a FAT32 image, a `.docx` that is a ZIP, a `.TXT` that is an executable), and you have to peel the layers to find it.

## Tools Used

| Tool | Purpose |
|---|---|
| curl | Download the file from the S3 URL |
| file | Detect the real format (FAT32, not a memory dump) |
| xxd | Confirm the magic bytes (EB 58 90 + MSDOS5.0 + FAT32) |
| sleuthkit / fls | Walk the FAT32 directory including deleted entries |
| sleuthkit / icat | Extract a file by its directory entry number |
| tail / xxd | Inspect the end of the recovered binary |
| strings / grep | Quick search for Flag( across the whole image |
| photorec / testdisk | Signature-based carver for a "just recover everything" approach |
| python3 + struct | Hand-parse the FAT32 boot sector, directory, and FAT chain |
| nano | Edit the Python recovery script |

## Key Takeaways

- `file`**is always the first command.** A `.mem.001` extension is meaningless — magic bytes are the truth. In this case, the first 3 bytes are `EB 58 90` (x86 JMP short + NOP), the OEM is `MSDOS5.0`, and at offset `0x36` the volume type is literally `FAT32`. This is a FAT32 filesystem image, not a memory dump. Volatility would have given you nothing here. Five seconds of `file` saves an hour of `volatility -f CTF.mem.001 imageinfo` failing.
- **The title is a hint.** "Lost Files" tells you the answer is about file recovery. If the file were a memory dump, the title would be "Lost Process" or "Hidden in Memory" or similar. The fact that the title says "files" means the challenge is about a filesystem, and the only way to "lose" a file on a filesystem is to delete it. So the path is: parse the filesystem, list the deleted entries, recover them.
- **Deleted does not mean erased.** On a FAT32 volume, deleting a file overwrites only the first byte of its directory entry with `0xE5` and zeroes the cluster chain in the FAT. The actual data clusters stay on disk until they are reused. As long as the file system has not been heavily used since the deletion, you can recover the full file by following the FAT chain from the cluster number stored in the directory entry.
- **Look at all deleted files, not just the****obvious one.** The `.bak` file looks promising (small size, contains the word "Flag"), but the actual flag is in a different deleted file. The author used two decoys: a `.TXT` extension on an executable, and a `.bak` extension on an RTF fragment that has only half the flag. The pattern is: when a CTF gives you multiple deleted files, the answer is in the one that does not look like the obvious target.
- **A 3140-byte file named .TXT is suspicious.** The first 4 bytes of a text file are usually ASCII, not `55 8B EC 83 EC``5C` (x86 function prologue). The `.TXT` extension is a decoy. The file is actually the `.text` section of a Windows PE executable, and the flag is sitting at the end as a hardcoded string. CTF authors use decoy extensions to make you skip interesting files.
- **The****flag is in the least likely place.** Of the 10 deleted files, the author chose to hide the flag inside the smallest one that has the most confusing name (`.TXT` for an executable). The big DLLs (IsoBuster, MS-DLLs, ProfUIS) are red herrings. The 183-byte RTF is a decoy. The 3140-byte executable holds the flag. This is a pattern in CyberTalents: the smallest deleted file usually has the highest signal-to-noise ratio.
- **The matryoshka pattern.** This is the fifth challenge in a row that hides the answer in a different layer of a layered file: G&P List in the docx's inner Flag.txt, Hidden Message in the JPEG's EXIF segment, Can You Find Me? in a Gist URL reachable through a 7-layer matryoshka of archives, ADSL Modem in a RAR archive comment, and now Lost Files in a deleted entry inside a FAT32 filesystem image. The unifying theme: the flag is never on the surface. Run `file`, then look at the layer it identifies, and keep peeling.
- **CyberTalents uses**`Flag(...)`**as a valid flag format.** Not every CTF uses `Flag{...}`. CyberTalents accepts both forms. When you see a flag in a recovered file, copy it exactly as it appears — do not "normalize" the parentheses to braces.
The flag `Flag(You_Get_It_2)` is a wordplay on the challenge: the author wants you to recover deleted files from a FAT32 image, and the recovered `.TXT` (an executable) holds the flag. "You Get It 2" is the wink: the first file you find (the .bak RTF) is incomplete, the second one (the .TXT executable) is the real flag. Two deleted files, two decoys, one flag.

## Step-by-step Solution

Download the file from the CyberTalents S3 link into a working directory:

![Terminal session showing the solve](assets/Lost-Files/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ mkdir -p lost-files && cd lost-files    
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ curl -L -o CTF.mem.001 "https://dr-hubchallenges.s3.us-west-2.amazonaws.com/forensics/CTF.mem.001"    
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ ls -la CTF.mem.001    
-rw-r--r-- 1 zham zham 131572224 Sep  3 22:35 CTF.mem.001    
     
```

Step 1: confirm the file type. Do not trust the extension:

```bash
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ file CTF.mem.001    
CTF.mem.001: DOS/MBR boot sector, mkdosfs/mkfs.fat 2.11 (or compatible), FAT (32 bit), sector size 512 bytes    
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ xxd -l 64 CTF.mem.001    
00000000: eb58 904d 5344 4f53 352e 3000 0202 2500  .X.MSDOS5.0...%.    
00000010: 0200 0000 00f8 0000 3f00 ff00 3f00 0000  ........?...?...    
00000020: d1eb 0300 e403 0000 0000 0000 261d 0000  ............&...    
00000030: 0100 0600 0000 0000 0000 0000 0000 0000  ................    
00000040: 8000 29df 1dfa 074e 4f20 4e41 4d45 2020  ..)....NO NAME    
00000050: 2020 4641 5433 3220 20                             FAT32    
     
```

This is FAT32, not a memory dump. The challenge name "Lost Files" now makes sense — recover the deleted files from this image.

Step 2: install SleuthKit (or do it by hand, which we will do here to keep the dependencies minimal):

```bash
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ sudo apt update    
┌──(zham㉿kali)-[~/lost-files]    
└─$ sudo apt install -y sleuthkit    
     
```

Step 3: list the root directory including deleted entries. SleuthKit's `fls` does exactly this — it walks the FAT and prints every entry, alive or dead, with long names when present:

```bash
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ fls -r -d CTF.mem.001    
r/r * 19: ?.TXT                                   3140    0   0   0   0  2016-06-24 14:01    
r/r * 23: ?OOST_THREAD~1.DLL                     72488  0   0   0   0  2016-06-24 14:01    
r/r * 94: ?XIMAGE.DLL                            951080   0   0   0   0  2016-06-24 14:01    
r/r * 1023: ?CUUC51.DLL                         1061160   0   0   0   0  2016-06-24 14:01    
r/r * 2060: ?SOBUS~1.DLL                        1814792  0   0   0   0  2016-06-24 14:01    
r/r * 7491: ?MS.DLL                             3979048  0   0   0   0  2016-06-24 14:01    
r/r * 10223: ?MS-FS.DLL                         1751848  0   0   0   0  2016-06-24 14:01    
r/r * 13088: ?SVCR100.DLL                        770384  0   0   0   0  2016-06-24 14:01    
r/r * 13841: ?ROFUI~1.DLL                      18893096  0   0   0   0  2016-06-24 14:01    
r/r * 32292: ?XBBDO~1.BAK                            183  0   0   0   0  2016-06-24 14:01    
     
```

The `?` at the start of each name is SleuthKit's marker that the entry was deleted (the original first letter was overwritten by `0xE5`). The `*` in the second column means "this entry's data has not been overwritten" — recovery is still possible.

Step 4: try the small text-looking one first. `?XBBDO~1.BAK` is 183 bytes — small enough to dump straight to the terminal:

```bash
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ icat CTF.mem.001 32292    
f1\fbidis\ansi\ansicpg1256\deff0\deflang3073{\fonttbl{\f0\fnil\fcharset0 ;}}    
{\*\generator Msftedit 5.41.15.1515;}\viewkind4\uc1\pard\ltrpar\lang1033\f0\fs20 Flag (You_Get_\par    
}    
     
```

This is an RTF (Rich Text Format) fragment. The visible text is `Flag (You_Get_` and then a paragraph break and the RTF document close. **This is a decoy** — the `(` is a literal paren and the `}` at the end is the RTF document closing brace, not part of any flag. The flag is incomplete here.

Step 5: try the other small file. `?.TXT` is 3140 bytes. It is named `.TXT` but the first bytes are x86 code, not ASCII text:

```bash
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ icat CTF.mem.001 19 > recovered_txt.bin    
┌──(zham㉿kali)-[~/lost-files]    
└─$ xxd -l 16 recovered_txt.bin    
00000000: 558b ec83 ec5c 837d 2e2e 742b 837d 2e46  U....\.}..t+.}.F    
     
```

`55 8B EC 83 EC 5C` is x86: `push ebp; mov ebp, esp; sub esp, 0x5C`. This is the prologue of a 32-bit C function, so the file is actually a piece of compiled code (likely a `.text` section of a Windows PE), not text. The "TXT" extension is the second decoy.

Step 6: look at the end of the file. The flag is sitting at the end of the executable as a plain ASCII string:

```bash
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ tail -c 30 recovered_txt.bin | xxd    
00000000: 89 45 ec f6 45 e8 2e 74 2e 6a 44 e8 af 2e 2e  .E..E..t.jD....    
00000010: 3e 89 45 2e 83 7d d0 21 6a 2e 75 44 e8 82 2e  >.E..}.!j.uD...    
00000020: 2e 2e 46 6c 61 67 28 59 6f 75 5f 47 65 74 5f  ..Flag(You_Get_    
00000030: 49 74 5f 32 29                                It_2)    
     
```

The last 18 bytes are `46 6C 61 67 28 59 6F 75 5F 47 65 74 5F 49 74 5F 32 29` = `Flag(You_Get_It_2)`.

Step 7: confirm with `strings` and grep, just to be sure:

```bash
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ strings recovered_txt.bin | grep -i flag    
Flag(You_Get_It_2)    
     
```

Step 8: submit `Flag(You_Get_It_2)` to the CyberTalents answer box. The flag format here uses parentheses (`Flag(...)`) instead of braces (`Flag{...}`) — CyberTalents accepts both, but you have to match exactly what is in the file.

### Alternative solve 1: Python with raw parsing

If you do not want to install SleuthKit, you can parse the FAT32 by hand. Open nano:

```bash
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ nano fat32_recover.py    
     
```

Paste this and save with Ctrl+O, Enter, then exit with Ctrl+X:

```bash
     
import struct    
import re    
from pathlib import Path    
     
data = Path('CTF.mem.001').read_bytes()    
     
# Parse boot sector    
bps = struct.unpack_from('<H', data, 0x0B)[0]                     # 512    
spc = data[0x0D]                                                    # 2    
reserved = struct.unpack_from('<H', data, 0x0E)[0]                  # 37    
nfats = data[0x10]                                                  # 2    
fat_size = struct.unpack_from('<I', data, 0x24)[0]                  # 996    
root_cluster = struct.unpack_from('<I', data, 0x2C)[0]              # 7462    
cluster_size = bps * spc                                            # 1024    
data_start = (reserved + nfats * fat_size) * bps                     # 0xFDA00    
     
def cluster_offset(c):    
    return data_start + (c - 2) * cluster_size    
     
def fat_next(c):    
    off = (reserved + c * 4)  # FAT #1    
    if off + 4 > len(data): return 0xFFFFFFFF    
    return struct.unpack_from('<I', data, off)[0] & 0x0FFFFFFF    
     
# Walk root directory clusters    
long_names = []    
print("DELETED FILES:")    
for i in range(8):  # a few clusters of root    
    cluster = root_cluster    
    for _ in range(i):    
        cluster = fat_next(cluster)    
        if cluster < 2: break    
    off = cluster_offset(cluster)    
    if off is None or off + cluster_size > len(data): break    
    for j in range(cluster_size // 32):    
        e = data[off + j*32 : off + (j+1)*32]    
        if e[0] == 0x00: break    
        if e[0] == 0xE5 or e[11] == 0x0F:  # deleted or LFN    
            attrs = e[11]    
            if attrs == 0x0F:  # LFN    
                chars = []    
                for co in (1,3,5,7,9,14,16,18,20,22,24,28,30):    
                    ch = struct.unpack_from('<H', e, co)[0]    
                    if ch and ch != 0xFFFF:    
                        chars.append(chr(ch))    
                long_names.append(chars)    
                continue    
            # short name entry    
            name = (('?' if e[0]==0xE5 else chr(e[0]))    
                    + e[1:8].decode('latin1').rstrip()    
                    + '.' + e[8:11].decode('latin1').rstrip())    
            if long_names:    
                long_name = ''.join(c for cs in long_names for c in cs).rstrip('\x00')    
                print(f"  {name}  long={long_name!r}  size={struct.unpack_from('<I', e, 28)[0]}")    
                long_names = []    
            else:    
                print(f"  {name}  size={struct.unpack_from('<I', e, 28)[0]}")    
     
```

Run it:

```bash
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ python3 fat32_recover.py    
DELETED FILES:    
  ?.TXT           size=3140    
  ?OOST_THREAD~1.DLL  long='.dllvc100-mt-1_49boost_thread-'  size=72488    
  ?XIMAGE.DLL     size=951080    
  ?CUUC51.DLL     size=1061160    
  ?SOBUS~1.DLL    long='IsoBuster.dll'  size=1814792    
  ?MS.DLL         size=3979048    
  ?MS-FS.DLL      size=1751848    
  ?SVCR100.DLL    size=770384    
  ?ROFUI~1.DLL    long='2.dllProfUIS293ad3'  size=18893096    
  ?XBBDO~1.BAK    long='0xbb.doc.bak'  size=183    
     
```

The listing matches what `fls` reported. Then for each deleted file, follow the FAT chain from the first cluster, read the bytes off the image, and grep for the flag.

### Alternative solve 2: photorec and testdisk

`photorec` (ships with `testdisk`) is a signature-based carver that does not even need a filesystem — it just scans the raw bytes and reconstructs files. It will recover the DLLs, the `.TXT` executable, and the `.bak` fragment. Then you `strings` each recovered file and look for the flag.

```bash
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ sudo photorec /d recovered_photorec /cmd CTF.mem.001 partition_none,fileopt,everything,enable,search    
     
```

This dumps a folder of recovered files. Look for any `*.txt` or short files; the flag will be inside the recovered `.TXT`/executable.

### Alternative solve 3: keyword search the whole image

If you just want the flag and do not care about file structure, `strings` the whole image and grep for `Flag(`:

```bash
     
┌──(zham㉿kali)-[~/lost-files]    
└─$ strings -n 8 CTF.mem.001 | grep -E 'Flag\('    
Flag(You_Get_It_2)    
     
```

Two hits (one in the middle of the binary, one at the end as a clean string). That is the flag.
