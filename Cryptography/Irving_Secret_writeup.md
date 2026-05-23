# Irving Secret — CyberTalents Writeup

**Challenge:** Irving Secret  
**Category:** Cryptography  
**Difficulty:** Medium  
**Points:** 100  
**Solves:** 640  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `flag{0eed48c187f783159a6ab6dba559d458}`

---

## Challenge Description

> *"Irving asks Tyrell to send the secret encoded by ROT13 can you find that secret."*

**Flag Format:** `flag{md5(secret)}`

---

## Solution

### Step 1: Analyze the PCAP File

The challenge gives us a `.pcapng` file. Let's examine it.

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ exiftool secret.pcapng
```

It's a packet capture with 21 TCP packets on localhost (`127.0.0.1:58190` ↔ `127.0.0.1:1234`). Let's extract the raw data using Python with Scapy:

```python
from scapy.all import *

packets = rdpcap('secret.pcapng')

all_data = b''
for i, pkt in enumerate(packets):
    if pkt.haslayer(Raw):
        all_data += bytes(pkt[Raw].load)

print(all_data[:100].decode('latin-1'))
```

Output:

```
ssq8ssr112op4578696600004q4q002n00000008001101000003000000010s88000001010003000000010n5p...
```

Looks like hex digits mixed with letters — but notice the letters are only **n**, **o**, **p**, **q**, **r**, **s**. There are no **a**, **b**, **c**, **d**, **e**, **f** which you'd normally see in hex. This is the ROT13 clue.

---

### Step 2: Recognize the ROT13 Trick

In standard hex, valid characters are `0-9` and `a-f`. If ROT13 is applied:

| Original | ROT13 |
|----------|-------|
| a → n    | n ← a |
| b → o    | o ← b |
| c → p    | p ← c |
| d → q    | q ← d |
| e → r    | r ← e |
| f → s    | s ← f |

So `ssq8ssr112...` decodes to `ffd8ffe112...` — that's a **JPEG** file header! (`FFD8` = SOI, `FFE1` = EXIF APP1)

---

### Step 3: Decode and Extract the JPEG

Using Python to reverse the ROT13 and convert hex to bytes:

```python
from scapy.all import *

packets = rdpcap('secret.pcapng')

all_data = b''
for i, pkt in enumerate(packets):
    if pkt.haslayer(Raw):
        all_data += bytes(pkt[Raw].load)

# ROT13 decode the hex letters
text = all_data.decode('latin-1')
rot13_map = str.maketrans('nopqrs', 'abcdef')
text_fixed = text.translate(rot13_map)

# Convert hex string to binary
decoded_bytes = bytes.fromhex(text_fixed)

# Save as JPEG
with open('decoded_image.jpg', 'wb') as f:
    f.write(decoded_bytes)

print(f"Saved {len(decoded_bytes)} bytes as decoded_image.jpg")
```

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 decode_secret.py
Saved 206124 bytes as decoded_image.jpg
```

---

### Step 4: View the Recovered Image — This is What Was Hidden!

After running the script, you get a JPEG file. Let's check it out:

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ file decoded_image.jpg
decoded_image.jpg: JPEG image data, EXIF standard

┌──(zham㉿kali)-[/media/sf_downloads]
└─$ exiftool decoded_image.jpg | head -20
```

Here's what the decoded image looks like — this is the actual **secret** that was sent through the pcap:

![Recovered Image - Mr. Robot still showing Irving and fsociety references](decoded_image.jpg)

> **What you see in the image:** A dimly lit, industrial-looking room or workshop. A character wearing glasses and a tie — this is **Irving** (played by Bobby Cannavale), one of the main characters from Mr. Robot who works for the Dark Army. The scene references the hacker group **fsociety**, who are known for wearing masks styled after the show's protagonist.

**Why does this matter?** The pcap file had a JPEG image hidden inside it — the "secret" that Irving asked Tyrell to send was literally this image! The ROT13 encoding was just the encryption layer hiding the JPEG headers so it wouldn't look like a normal image file in the packet capture. Once you decode the ROT13, the JPEG headers (`FFD8 FFE1`) appear and the image can be reconstructed.

---

### Step 5: Compute the Flag — MD5 of the Image

The challenge says `flag{md5(secret)}` — the "secret" is the recovered image itself. Let's MD5 it:

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ md5sum decoded_image.jpg
0eed48c187f783159a6ab6dba559d458  decoded_image.jpg
```

Or using Python:

```python
import hashlib

with open('decoded_image.jpg', 'rb') as f:
    img_data = f.read()

md5_hash = hashlib.md5(img_data).hexdigest()
print(f"flag{{{md5_hash}}}")
```

```
flag{0eed48c187f783159a6ab6dba559d458}
```

---

## Flag

```
flag{0eed48c187f783159a6ab6dba559d458}
```

---

## Key Takeaway

The trick was recognizing that the hex characters `a-f` had ROT13 applied to them (`n-s`). This hid the JPEG file signature. If you ever see hex-looking data with letters only in the `n-s` range instead of `a-f`, ROT13 encoding on hex is the culprit.

**Tools used:**
- **Scapy** — Extract TCP stream from pcap
- **Python** — ROT13 decode + hex-to-binary conversion
- **CyberChef** — Alternative: ROT13 recipe + Hex decode
- **md5sum** — Hash the image for the flag
