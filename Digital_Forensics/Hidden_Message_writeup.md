# Hidden Message — Writeup

**Challenge:** Hidden Message  

---

## Background Knowledge (Read This First!)

This is another beginner warm-up, just like `G&P List`. The file is a `.jpg` image, and a JPEG is a binary file that can carry hidden payloads in a few common places:

- **EXIF / App1 segments** - JPEG allows extra metadata segments. Anything stored in one of these shows up as a printable run when you `strings` the file.
- **End-of-file padding** - Many tools ignore everything after the JPEG end marker `FF D9`. You can append any data here and most viewers still open the file.
- **EXIF comment, GPS, author** - the standard `exiftool` places.
- **LSB / pixel tricks** - actual steganography; needs tools like `zsteg`, `steghide`, or `outguess`.
The challenge hint says "submit Flag in MD5 Format". That is a format instruction, not a hint that you have to crack the hash. The flag is a 32-character hex string hidden in the file - we just have to read it.

For this challenge, the flag sits right next to the `ASCII` text in the JFIF/EXIF area, well before the JPEG end marker. The fastest path is the same one we used for G&P List: `strings -n 8` and `grep -oE "[a-f0-9]{32}"`. No JPEG-aware tool needed.

## What Happened Internally

1. **Download** the file from the CyberTalents S3 link. It is 63,516 bytes - small, easy to inspect.

2. **Check the magic** with `xxd -l 4`. We get `FF D8 FF E0`, which is the standard JFIF JPEG header (`FF D8` is the SOI marker, `FF E0` is the APP0/JFIF segment). So this is a real JPEG, not a renamed file.

3. **Find the JPEG end marker** by searching for the last `FF D9`. It is at offset 63,514 of a 63,516-byte file, with 0 bytes after it. So there is no data appended after the image. The flag must be inside the JPEG stream, not hidden past the end.

4. **Run**`strings -n 8`. The default minimum length is 4; raising it to 8 kills the EXIF XML noise and leaves only the payloads the author dropped in on purpose. The output includes a single 32-char hex run at offset 194: `b1a1f2855d2428930e0c9c4ce10500d5`.

5. **Filter with**`grep -oE "[a-f0-9]{32}"`. The regex matches only clean MD5-shaped runs. The same MD5 comes out: `b1a1f2855d2428930e0c9c4ce10500d5`.

6. **Inspect the context** to make sure it is really the answer. The bytes around offset 194 read `\x00...ASCII\x00\x00\x00b1a1f2855d2428930e0c9c4ce10500d5\xff\xdb`. So the JPEG put a literal string `ASCII` in a metadata segment, then 4 NUL bytes, then the 32-char MD5, then the next JPEG segment. It is the right spot and the right shape.

7. **Submit** the MD5. The challenge accepts it as the answer.

## Tools Used

| Tool | Purpose |
|---|---|
| curl | Download the JPEG from the S3 URL |
| xxd | Confirm the magic bytes (FF D8 FF E0) |
| python3 | Locate the last FF D9 and dump context bytes |
| strings -n 8 | Pull every printable run of 8+ characters out of the JPEG |
| grep -oE | Keep only runs that look like a 32-char MD5 hash |
| exiftool | Alternative path - dump JPEG metadata and grep the MD5 |
| nano | Edit the small Python helper script |

## Key Takeaways

- `strings`**works on any binary**, including JPEGs, PDFs, EXEs, and ZIPs. The bytes that form a "printable run" do not have to be in the visible image - they can be in the EXIF/App segments, in the comment fields, or anywhere a tool wrote ASCII metadata. This is why beginner forensics challenges so often fall to `strings` + `grep` in a single line.
- **JPEG end marker is**`FF D9`**and it almost always sits at the very end.** If `len(file) - position_of_FF_D9 - 2` is greater than 0, the author appended something past the image (this is a common hide for stego CTFs). If it is 0, the flag is inside the JPEG stream - usually in EXIF, XMP, or a user comment.
- **EXIF / App segments keep the bytes printable.** Most metadata fields in a JPEG are ASCII, so `strings` will pick them up cleanly. `exiftool` just gives a more structured view of the same bytes. For a quick win on a `Submission in MD5` challenge, `strings -n 8` + `grep -oE "[a-f0-9]{32}"` is the fastest path - no JPEG-aware tool needed.
- **When the answer is an MD5, the answer is the MD5.** This challenge says "Submit Flag in MD5 Format", which is a format instruction, not a hint that you need to crack the hash. Paste the 32-char hex string straight in. Do not waste time rainbow-tabling `b1a1f2855d2428930e0c9c4ce10500d5` - it is the flag, not a hash of the flag.
The flag `b1a1f2855d2428930e0c9c4ce10500d5` is itself an MD5 hash, just like the G&P List flag. The wordplay is in the challenge text: "Submit Flag in MD5 Format". The flag is the hash that is hiding inside the JPEG. We did not have to compute or crack anything - we just had to read it out. The attacker hid a 32-character string right next to the literal word `ASCII` in the EXIF segment, knowing most beginners would view the image in a photo viewer instead of running `strings` on the raw bytes.

## Step-by-step Solution

Download the file from the CyberTalents S3 link into a working directory:

![Terminal session showing the solve](assets/Hidden_Message/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ mkdir -p hidden-message && cd hidden-message    
     
┌──(zham㉿kali)-[~/hidden-message]    
└─$ curl -L -o h_m.jpg "https://dr-hubchallenges.s3.us-west-2.amazonaws.com/h_m.jpg"    
     
┌──(zham㉿kali)-[~/hidden-message]    
└─$ ls -la h_m.jpg    
-rw-r--r-- 1 zham zham 63516 Sep  3 20:10 h_m.jpg    
     
```

Check the magic and the JPEG end marker:

```bash
     
┌──(zham㉿kali)-[~/hidden-message]    
└─$ xxd -l 4 h_m.jpg    
00000000: ffd8 ffe0                             ....    
     
┌──(zham㉿kali)-[~/hidden-message]    
└─$ python3 -c "d=open('h_m.jpg','rb').read(); e=d.rfind(b'\\xff\\xd9'); print('end-of-image at', e, 'of', len(d)); print('bytes after FFD9:', len(d)-e-2)"    
end-of-image at 63514 of 63516    
bytes after FFD9: 0    
     
```

Magic `FF D8 FF E0` is a standard JFIF JPEG. The end marker `FF D9` is at the very end of the file, so there is no data appended after the image - the flag must be inside the JPEG stream itself (most likely in an EXIF/App segment).

Now run `strings -n 8` and grep for MD5-shaped runs:

```bash
     
┌──(zham㉿kali)-[~/hidden-message]    
└─$ strings -n 8 h_m.jpg | grep -oE "[a-f0-9]{32}"    
b1a1f2855d2428930e0c9c4ce10500d5    
     
```

One 32-char hex string. That is the flag.

To see where it lives inside the file, look at the bytes around it:

```bash
     
┌──(zham㉿kali)-[~/hidden-message]    
└─$ python3 -c "    
d=open('h_m.jpg','rb').read()    
print('Context around the flag:')    
print('hex :', d[180:230].hex(' '))    
print('repr:', repr(d[180:230]))    
"    
hex : 00 00 00 00 00 00 41 53 43 49 49 00 00 00 62 31 61 31 66 32 38 35 35 64 32 34 32 38 39 33 30 65 30 63 39 63 34 63 65 31 30 35 30 30 64 35 ff db 00 43    
repr: b'\x00\x00\x00\x00\x00\x00ASCII\xx00\x00\x00b1a1f2855d2428930e0c9c4ce10500d5\xff\xdb\x00C'    
     
```

The flag sits right after the literal word `ASCII` (bytes `41 53 43 49 49`). It is 4 zero bytes after `ASCII`, then the 32-char MD5, then the next JPEG marker `FF DB` (a quantization table). So the JPEG put the flag inside an EXIF-style metadata segment as a plain ASCII string.

The challenge says "Submit Flag in MD5 Format", so we paste the MD5 straight into the Answer box: `b1a1f2855d2428930e0c9c4ce10500d5`. Submit.

### Alternative solve 1: exiftool + grep

If you prefer the more forensic path, run `exiftool` first, then grep the whole output for the MD5:

```bash
     
┌──(zham㉿kali)-[~/hidden-message]    
└─$ exiftool h_m.jpg | grep -oE "[a-f0-9]{32}"    
b1a1f2855d2428930e0c9c4ce10500d5    
     
```

Same answer, different tool. `exiftool` will show the flag as one of the "User Comment" or "Description" style fields.

### Alternative solve 2: Python one-liner

If `strings` and `exiftool` are not available, Python works too. Open nano:

```bash
     
┌──(zham㉿kali)-[~/hidden-message]    
└─$ nano hunt.py    
     
```

Paste this and save with Ctrl+O, Enter, then exit with Ctrl+X:

```bash
     
import re    
import sys    
     
data = open(sys.argv[1], "rb").read()    
for m in re.finditer(rb"[a-f0-9]{32}", data):    
    print(m.group().decode())    
     
```

Run it:

```bash
     
┌──(zham㉿kali)-[~/hidden-message]    
└─$ python3 hunt.py h_m.jpg    
b1a1f2855d2428930e0c9c4ce10500d5    
     
```

Same answer.
