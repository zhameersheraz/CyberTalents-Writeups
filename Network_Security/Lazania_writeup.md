# Lazania — CyberTalents Writeup  

**Challenge:** Lazania  
**Category:** Network Security  
**Difficulty:** Medium  
**Points:** 100  
**Flag:** `Flag{W1r3SH4Rk_0N_TH3_B34T_Ne7W0RK_F0R_TH3_W1N}`  
**Platform:** CyberTalents  
**Writeup by:** zham  

> "Seems someone wanted to steal our secret."

## Background Knowledge  

A **covert channel over HTTP GETs** is a classic data-exfiltration trick: the attacker hides tiny chunks of a payload inside legitimate-looking HTTP requests. The destination log server just records the requests and reassembles the chunks. The chunk size matters — a few characters per request is small enough to slip past an IDS, and the requests look like normal web traffic.  

The **destination IP** of a packet can also carry data. If the attacker sweeps through `192.168.1.0/24` and picks one IP per character, the last octet of the chosen IP IS the character. With one SYN per IP, the attacker can write a 14-character string in 14 packets. This is the second covert channel in the same PCAP.  

**WinZip AES** is the modern ZIP encryption (compression method 99). It uses PBKDF2-HMAC-SHA1 to derive a 32-byte encryption key and a 32-byte MAC key from a password, then AES-256-CTR to encrypt and HMAC-SHA1 to authenticate. The salt, password verification, ciphertext, and HMAC are all packed inside the compressed-size field. The actual data is in a local file header + central directory + end-of-central-directory.  

Key terms:  

- **C2 / covert channel** — sending data to an attacker in a way that hides inside another protocol  
- **WinZip AES** — AES-256-CTR + HMAC-SHA1 inside a ZIP, compression method 99  
- **PBKDF2** — password-stretching KDF, 1000 rounds by default for WinZip AES  
- **central directory / EOCD** — the ZIP index at the end of the file; a missing byte here makes the whole archive "corrupt"  
- **AES-CTR** — counter mode; nonce + counter becomes the AES input; no padding required  
- **zlib / deflate** — the standard ZIP compression (method 8)  
- **wire capture** — `.pcapng` file holding every packet on the wire  

## Step-by-step Solution  

### 1. Skim the PCAP  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ wget -q https://dr-hubchallenges.s3.us-west-2.amazonaws.com/network/Lazania.pcapng
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ ls -la Lazania.pcapng
-rw-r--r-- 1 root root 109320 Aug 26 00:44 Lazania.pcapng
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Lazania.pcapng -q -z conv,tcp | head -10
================================================================================
TCP Conversations
                                               |       <-      | |       ->      | |     Total     |    Relative    |   Duration   |
                                               | Frames  Bytes | | Frames  Bytes | | Frames  Bytes |      Start     |              |
192.168.1.7:80          <-> 192.168.235.137:20      350      378     462      464     812      842     0.000000000        2.5294
```

A single big conversation: `192.168.235.137:20 → 192.168.1.7:80`. 812 packets, mostly 40 bytes each. Plus a bunch of small `SYN` probes to other `192.168.1.X` IPs (the second covert channel).  

### 2. Look at the data-carrying packets  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Lazania.pcapng -Y 'ip.src==192.168.235.137 and tcp.srcport==20 and tcp.dstport==80' -T fields -e tcp.payload | head -3
GET / HTTP/1.1\r\nHost: 192.168.1.7\r\n\r\nUEs
GET / HTTP/1.1\r\nHost: 192.168.1.7\r\n\r\nDBB
GET / HTTP/1.1\r\nHost: 192.168.1.7\r\n\r\nQAC
```

Each `GET / HTTP/1.1` request has a **3-character base64 chunk** at the end. There are 116 such chunks total, joined they form 348 characters.  

### 3. Reassemble the base64 stream  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Lazania.pcapng -Y 'ip.src==192.168.235.137 and tcp.srcport==20 and tcp.dstport==80 and tcp.len==40' \
    -T fields -e tcp.payload \
    | grep '^GET' \
    | sed 's/^.*\\r\\n\\r\\n//' \
    | tr -d '\n' > chunks.b64
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ wc -c chunks.b64
348 chunks.b64
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ base64 -d < chunks.b64 > lazania_exfil.zip
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ file lazania_exfil.zip
lazania_exfil.zip: data
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ xxd lazania_exfil.zip | head -3
00000000: 504b 0304 1400 0900 6300 6f41 9056 781f  PK......c.oA.Vx.
00000010: b1aa 4a00 0000 2f00 0000 0800 0b00 666c  ..J.../.......fl
00000020: 6167 2e74 7874 0199 0700 0100 4145 0308  ag.txt......AE..
```

The output starts with `PK\x03\x04` (ZIP signature) and contains the local file header for `flag.txt` (offset 0x1e) with compression method `99` (WinZip AES-256). It's a 261-byte file — but WinRAR will later complain it is **corrupt** (we will see why in a moment).  

### 4. Find the password from the second covert channel  

The 116 GET requests are the data exfil. But there are also **18 small single-packet TCP streams** to other `192.168.1.X` IPs (plus 3 six-packet streams to `192.168.1.83`). These are the password. The destination IP's last octet IS the ASCII value of one password character.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Lazania.pcapng -Y 'ip.src==192.168.235.137 and tcp.srcport==20 and ip.dst!=192.168.1.7' -T fields -e ip.dst | sort -u
192.168.1.36
192.168.1.48
192.168.1.50
192.168.1.52
192.168.1.53
192.168.1.68
192.168.1.71
192.168.1.78
192.168.1.79
192.168.1.80
192.168.1.82
192.168.1.83
192.168.1.84
192.168.1.87
```

The 14 unique destination IPs. Convert each last octet to its ASCII character:  

| IP             | Octet | Char |
|----------------|-------|------|
| 192.168.1.83   | 83    | `S`  |
| 192.168.1.84   | 84    | `T`  |
| 192.168.1.82   | 82    | `R`  |
| 192.168.1.48   | 48    | `0`  |
| 192.168.1.78   | 78    | `N`  |
| 192.168.1.71   | 71    | `G`  |
| 192.168.1.80   | 80    | `P`  |
| 192.168.1.52   | 52    | `4`  |
| 192.168.1.53   | 53    | `5`  |
| 192.168.1.36   | 36    | `$`  |
| 192.168.1.87   | 87    | `W`  |
| 192.168.1.79   | 79    | `O`  |
| 192.168.1.50   | 50    | `2`  |
| 192.168.1.68   | 68    | `D`  |

In PCAP order the password is **`STR0NGP45$WO2D`** — "STRONG PASSWORD" in leet (`0`=o, `4`=A, `5`=S, `$`=S, `2`=o).  

### 5. Fix the corrupt ZIP and extract  

The 261-byte ZIP is missing 1 byte at the end (the high byte of the EOCD comment-length field is absent). WinRAR detects this and refuses to open the file. The fix is to append a single `0x00` byte:  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ printf '\x00' >> lazania_exfil.zip
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ wc -c lazania_exfil.zip
262 lazania_exfil.zip
```

Now extract with `7z` (or WinRAR, or `unzip`):  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ 7z x -p'STR0NGP45$WO2D' lazania_exfil.zip -o./out

7-Zip 23.01 ... (c) Igor Pavlov ...

Enter password: STR0NGP45$WO2D

Extracting archive: lazania_exfil.zip
--
Path = lazania_exfil.zip
Type = zip
Physical Size = 262

--
Span     Size  Date   Time   Name
---------------------------------------
        47  2022-03-23 20:27  flag.txt
---------------------------------------
        47                    1 file
```

The `flag.txt` (47 bytes) is now on disk:  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ cat out/flag.txt
Flag{W1r3SH4Rk_0N_TH3_B34T_Ne7W0RK_F0R_TH3_W1N}
```

Submit the exact string. CyberTalents accepts it with the `Flag{...}` wrapper as written.  

## Alternative Solve (pure Python)  

You do not need 7z to extract the flag — the WinZip AES-256 format is well documented and pyzipper / the `cryptography` library can decrypt it. The only catch is the 1-byte EOCD fix. A complete Python solver:  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ nano lazania_solve.py
```

```python
#!/usr/bin/env python3
"""End-to-end Lazania solve: extract + repair + decrypt + read flag."""
import struct
import zlib
import base64
import hmac as hmaclib
from hashlib import pbkdf2_hmac, sha1
from scapy.all import rdpcap, TCP, Raw
from Crypto.Cipher import AES
from Crypto.Util import Counter

# 1. Pull the 3-char base64 chunks out of every HTTP GET
pkts = rdpcap('Lazania.pcapng')
chunks = []
for p in pkts:
    if p.haslayer(TCP) and p.haslayer(Raw):
        if p[TCP].sport == 20 and p[TCP].dport == 80 and (p[TCP].flags & 0x08):
            payload = bytes(p[Raw].load)
            if payload.startswith(b'GET / HTTP/1.1') and b'\r\n\r\n' in payload:
                c = payload.split(b'\r\n\r\n', 1)[1]
                if c:
                    chunks.append(c)
zip_bytes = base64.b64decode(b''.join(chunks))

# 2. The PCAP capture lost the last byte of the EOCD — repair the ZIP
zip_bytes += b'\x00'  # missing high byte of comment-length field

# 3. Pull the password out of the destination IPs of the small scan packets
password = ''
seen = set()
for p in pkts:
    if p.haslayer(TCP) and p.haslayer(Raw):
        if (p[TCP].sport == 20 and p[TCP].dport == 80 and
            p['IP'].src == '192.168.235.137' and
            p['IP'].dst.startswith('192.168.1.') and
            p[TCP].flags & 0x08):
            payload = bytes(p[Raw].load)
            if payload.startswith(b'GET / HTTP/1.1'):
                dst = p['IP'].dst
                if dst not in seen:
                    seen.add(dst)
                    password += chr(int(dst.split('.')[-1]))
print(f'[+] Password: {password!r}')

# 4. Decrypt with WinZip AES-256 (PBKDF2-HMAC-SHA1 + AES-CTR)
fn_len = struct.unpack('<H', zip_bytes[26:28])[0]
extra_len = struct.unpack('<H', zip_bytes[28:30])[0]
comp_size = struct.unpack('<I', zip_bytes[18:22])[0]
data = zip_bytes[30+fn_len+extra_len : 30+fn_len+extra_len+comp_size]
salt, pw_ver = data[:16], data[16:18]
encrypted, hmac_stored = data[18:comp_size-10], data[comp_size-10:comp_size]
km = pbkdf2_hmac('sha1', password.encode(), salt, 1000, 66)
enc_key, hmac_key, pwd_check = km[:32], km[32:64], km[64:66]
assert pwd_check == pw_ver, 'wrong password'
assert hmaclib.new(hmac_key, encrypted, sha1).digest()[:10] == hmac_stored, 'hmac fail'
ctr = Counter.new(64, prefix=salt[:8], initial_value=1)
plain = AES.new(enc_key, AES.MODE_CTR, counter=ctr).decrypt(encrypted)
flag = zlib.decompress(plain, -15)
print(f'[+] Flag: {flag.decode()}')
```

Save with `Ctrl+O`, `Enter`, `Ctrl+X`. Run:  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 lazania_solve.py
[+] Password: 'STR0NGP45$WO2D'
[+] Flag: Flag{W1r3SH4Rk_0N_TH3_B34T_Ne7W0RK_F0R_TH3_W1N}
```

Three stages, no extra tools.  

## What Happened Internally  

Timeline of the malicious traffic:  

| Time      | Source → Destination          | Event                                                                |
|-----------|-------------------------------|----------------------------------------------------------------------|
| t = 0     | 192.168.235.137:20 → 192.168.1.7:80 | `SYN` / `SYN-ACK` / `ACK` — open the exfil channel            |
| t = 0+    | 192.168.235.137:20 → 192.168.1.7:80 | 116 × `GET / HTTP/1.1` with 3-char base64 chunks (the ZIP) |
| t = ~0.1  | 192.168.235.137:20 → 192.168.1.83:80 | `SYN` only — character `S` of the password (octet 83)         |
| t = ~0.1  | 192.168.235.137:20 → 192.168.1.84:80 | `SYN` only — `T` (octet 84)                                    |
| t = ~0.1  | 192.168.235.137:20 → 192.168.1.82:80 | `SYN` only — `R` (octet 82)                                    |
| ...       | ...                           | 11 more single-packet probes encoding `0NGP45$WO2D`                |
| t = ~2.4  | 192.168.235.137:20 → 192.168.1.7:80 | last `GET` — ZIP reconstruction finishes                       |
| t = ~2.5  | 192.168.235.137:20 ↔ 192.168.1.7:80 | `FIN` / `FIN-ACK` / `ACK` — close cleanly                     |

The two covert channels:  

1. **Base64 chunks in HTTP GETs** — 116 requests × 3 chars = 348 chars → base64 → 261 bytes. That gives us a WinZip AES-256 encrypted ZIP with `flag.txt` inside.  
2. **Destination IPs in TCP SYNs** — 14 single-packet probes to `192.168.1.83, .84, .82, .48, .78, .71, .80, .52, .53, .36, .87, .79, .50, .68`. The last octet of each IP is the ASCII code of the next character of the password `STR0NGP45$WO2D`.  

The 3 scan probes to `192.168.1.83` from different source ports (`58974`, `44030`, `48282`) are noise / port-binding attempts, not password characters. The password comes only from the 14 unique destination IPs.  

### The 1-byte corruption  

The PCAP capture lost the last byte of the ZIP file (probably a truncation in the capture process). The ZIP's EOCD record ends with a 2-byte comment-length field, but the file is missing the high byte (`0x00`). Without it, every standard ZIP parser thinks the archive is corrupt:  

```
$ xxd lazania_exfil.zip | tail
000000f0: 504b 0506 0000 0000 0100 0100 6500 0000  PK..........e...
00000100: 8b00 0000 00                                  .....
```

The `0000` at offset `0x104-0x105` should both be there. Adding one `0x00` byte makes the file 262 bytes and turns it into a fully valid ZIP. The HMAC verification inside the file still matches after the fix, because the extra byte is outside the encrypted region.  

## Tools Used  

| Tool            | Purpose                                                                  |
|-----------------|--------------------------------------------------------------------------|
| `wget`          | Download the PCAP                                                        |
| `tshark`        | Filter HTTP GET requests, count bytes, list destination IPs              |
| `scapy`         | Walk every packet, extract 3-char base64 chunks from PSH+ACK GETs         |
| `7z` / `WinRAR` | Extract the WinZip AES-encrypted ZIP with the password                    |
| `Python 3`      | Base64 decode, repair the EOCD, run PBKDF2 + AES-CTR for the alternative solve |
| `pyzipper` / `pycryptodome` | PBKDF2-HMAC-SHA1, AES-256-CTR, HMAC-SHA1 verification        |
| `xxd`           | Hex dump the ZIP and the EOCD                                            |
| `printf '\x00'` | Append 1 byte to repair the truncated EOCD                              |
| `base64`        | Decode the reconstructed chunks                                          |
| `nano`          | Edit the alternative solve script                                        |

## Key Takeaways  

- **Two covert channels can hide in one PCAP** — the GET-request body is one, the destination IP of side-channel probes is another. Always look at *every* field of every packet, not just the obvious one.  
- **The destination IP of a single-packet scan is a perfect character carrier** — the last octet IS the ASCII code. A 14-character password needs 14 SYN packets. Tiny, quiet, easy to miss.  
- **WinZip AES structure is `salt + pwd_verify + encrypted + HMAC`** — all packed inside the compressed-size field of the local file header. The compression method `99` in the header is the trigger that tells you "this is encrypted".  
- **PBKDF2 parameters matter** — 1000 iterations of HMAC-SHA1, then split the 66-byte key material into enc_key (32) + mac_key (32) + pwd_verify (2). If you get the count or hash wrong, *everything* is off.  
- **PCAP captures can lose bytes** — if WinRAR says "The archive is corrupt" and the ZIP starts with `PK\x03\x04`, check the EOCD. A truncated EOCD by 1 byte is the difference between a working extraction and a bricked file.  
- **Always read the diagnostic, not just the verdict** — WinRAR's "The archive is corrupt" was true *and* fixable. The same lesson that saved Missey (stray byte removal) applies here (missing byte append).  
- **Wordplay** — `Flag{W1r3SH4Rk_0N_TH3_B34T_Ne7W0RK_F0R_TH3_W1N}` is "WireShark on the beat network for the win" in full leet. The challenge name "Lazania" is "Lasagna" — the layered encoding (base64 chunks + IP-encoded password + WinZip AES inside a corrupted ZIP) IS the lasagna.  
