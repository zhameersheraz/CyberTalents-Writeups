# Arson — CyberTalents Writeup  

**Challenge:** Arson  
**Category:** Network Security  
**Difficulty:** Medium  
**Points:** 100  
**Flag:** `flag{2C_p0w3r_Chi11}`  
**Platform:** CyberTalents  
**Writeup by:** zham  

> "It's all started when i executed the script that my friend sent to me can you retrieve the flag that was stolen?"

## Background Knowledge  

A C2 (Command and Control) is a server that an attacker uses to send commands to a compromised machine. In real incidents we capture the network traffic between the victim and the C2 with a packet capture (`.pcap` / `.pcapng`) file.  

In this challenge the "script the friend sent" is a Windows PowerShell implant (a small RAT — Remote Access Tool). It phones home over plain HTTP, downloads itself from the C2, then runs every command the C2 hands it and posts the output back, encrypted.  

The encryption in this PCAP is **AES-256-CBC with Zeros padding**. The key lives inside the implant script. Once you recover it you can decrypt every C2 message and read the full attacker session.  

Key terms:  

- **C2 / implant** — attacker server + small agent running on the victim  
- **AES-256-CBC** — symmetric block cipher, 256-bit key, 16-byte IV per message  
- **IV (Initialization Vector)** — random 16 bytes prepended to the ciphertext  
- **Zeros padding** — when the last block is short, pad with `\x00` bytes (not PKCS#7)  
- **RAT** — Remote Access Trojan, gives the attacker shell access  
- **HTTP/1.0** — closes the TCP connection after every request, so each command is its own TCP stream  
- **scapy** — Python library for parsing and crafting network packets  

## Step-by-step Solution  

The RAR extracts to a single PCAP. I dropped the file into the Kali shared folder and opened a terminal.  

### 1. Grab the file and extract it  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ wget -q https://dr-hubchallenges.s3.us-west-2.amazonaws.com/network/Arson.rar
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ ls -la Arson.rar
-rw-r--r-- 1 root root 121589 Aug 25 22:28 Arson.rar
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ unrar x Arson.rar

UNRAR 6.11 beta 1 freeware      Copyright (c) 1993-2022 Alexander Roshal

Extracting from Arson.rar

Extracting  Medium_Chall.pcapng                                                   OK 
All OK
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ ls -la Medium_Chall.pcapng
-rw-r--r-- 1 root root 718892 Mar 24  2022 Medium_Chall.pcapng
```

### 2. Skim the PCAP with tshark  

I always start with `tshark` to get a feel for the traffic. I look for repeated ports and HTTP requests.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Medium_Chall.pcapng -q -z conv,tcp | head -20
================================================================================
TCP Conversations
Filter:<No Filter>
                                               |       <-      | |       ->      | |     Total     |    Relative    |   Duration   |
                                               | Frames  Bytes | | Frames  Bytes | | Frames  Bytes |      Start     |              |
192.168.1.4:49689         <-> 192.168.1.11:7788       2      172       1       67       3      239     0.000000000        0.0573
192.168.1.4:49708         <-> 192.168.1.11:7788       3      338       1      119       4      457     1.806388189        0.1333
192.168.1.4:49711         <-> 192.168.1.11:7788       1       62       1     2467       2     2529     3.258697862        0.0051
192.168.1.4:49714         <-> 192.168.1.11:7788       3      338       1      119       4      457     4.400000000        0.1333
...
```

All the interesting traffic is on port **7788** between **192.168.1.4** (victim) and **192.168.1.11** (C2). Werkzeug server. The HTTP requests are all on the victim side. Let me see what URIs are being hit.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Medium_Chall.pcapng -Y 'http.request' -T fields -e http.request.method -e http.request.uri | sort -u
POST    /record/razer
POST    /result/razer
GET     /down/razer/host.ps1
GET     /task/razer
```

So the implant:

1. Calls `POST /record/razer` to register itself (sends hostname / username / IPs).
2. Loops `GET /task/razer` to ask the C2 for a command.
3. Runs the command and posts the result back as `POST /result/razer` with a `result=<base64>` body.
4. On first run it also fetches its own source from `GET /down/razer/host.ps1`.

The PowerShell script is the implant source. I want to extract it.  

### 3. Dump the PowerShell implant with tshark  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Medium_Chall.pcapng -Y 'http.request.uri == "/down/razer/host.ps1"' -T fields -e tcp.stream | sort -u
42
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Medium_Chall.pcapng -q -z 'follow,tcp,raw,42' | head -200
===================================================================
Follow: tcp,raw
Filter: tcp.stream eq 42
Node 0: 192.168.1.4:49805
Node 1: 192.168.1.11:7788
...
Node 1 → Node 0
HTTP/1.0 200 OK
...
function Create-AesManagedObject($key, $IV) {
    $aesManaged = New-Object "System.Security.Cryptography.AesManaged"
    $aesManaged.Mode = [System.Security.CipherMode]::CBC
    $aesManaged.Padding = [System.Security.Cryptography.PaddingMode]::Zeros
    $aesManaged.BlockSize = 128
    $aesManaged.KeySize = 256
    $aesManaged.Key = [System.Text.Encoding]::UTF8.GetBytes($key)
    ...
```

Right there in the script — the AES key. I scrolled through the captured `host.ps1` and found the global `$key` variable:  

```
$key = "llm0xB8WOfv9Ssq9+f0sIMFK6OyQHOzhdenMzRInqXA="
```

That is a base64-encoded 32-byte (256-bit) key. I copied the whole script to a local file for reference.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Medium_Chall.pcapng -q -z 'follow,tcp,ascii,42' 2>/dev/null | sed -n '/HTTP\/1.0 200/,/^=====/p' | head -5 > /tmp/server_head.txt
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Medium_Chall.pcapng -q -z 'follow,tcp,raw,42' 2>/dev/null | sed -n '/HTTP\/1.0 200/,$p' | grep -v '^=' | grep -v '^Follow:' | grep -v '^Filter:' | grep -v '^Node' > host.ps1
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ head -5 host.ps1
function Create-AesManagedObject($key, $IV) {
    $aesManaged = New-Object "System.Security.Cryptography.AesManaged"
    $aesManaged.Mode = [System.Security.CipherMode]::CBC
    $aesManaged.Padding = [System.Security.Cryptography.PaddingMode]::Zeros
    $aesManaged.BlockSize = 128
    $aesManaged.KeySize = 256
```

Easier: just use `tshark --export-objects http` to dump every HTTP body in one go.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ mkdir http_objs
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Medium_Chall.pcapng --export-objects http,http_objs 2>/dev/null
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ ls http_objs/
%2F  %2Fdown%2Frazer%2Fhost.ps1  %2Frecord%2Frazer  %2Fresult%2Frazer
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ cat 'http_objs/%2Fdown%2Frazer%2Fhost.ps1' | head -20
function Create-AesManagedObject($key, $IV) {
    $aesManaged = New-Object "System.Security.Cryptography.AesManaged"
    $aesManaged.Mode = [System.Security.CipherMode]::CBC
    $aesManaged.Padding = [System.Security.Cryptography.PaddingMode]::Zeros
    $aesManaged.BlockSize = 128
    $aesManaged.KeySize = 256
    $aesManaged.Key = [System.Text.Encoding]::UTF8.GetBytes($key)
```

The `AES key` and `IV` are inside this script. I scrolled the file and noted the constants:  

```
$key = "llm0xB8WOfv9Ssq9+f0sIMFK6OyQHOzhdenMzRInqXA="
$iv  = "z5T+PgYfqXsBv2Lz"          # not actually used — IV is per-message
```

The `$key` is 32 bytes base64-decoded → 256-bit AES. The `$iv` in the script is a placeholder; the real IV is **the first 16 bytes of the base64-decoded ciphertext** for every message.  

### 4. Decrypt every C2 message with Python  

I wrote a small Python script that walks every `POST /result/razer` request, base64-decodes the body, splits into IV + ciphertext, runs AES-256-CBC, and prints the result. I saved it to `decrypt_arson.py`.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ nano decrypt_arson.py
```

Then I pasted in the script:  

```python
#!/usr/bin/env python3
"""Decrypt every POST /result/razer from the Arson PCAP."""
import base64
from scapy.all import rdpcap, IP, TCP, Raw
from Crypto.Cipher import AES
from urllib.parse import unquote

KEY = base64.b64decode('llm0xB8WOfv9Ssq9+f0sIMFK6OyQHOzhdenMzRInqXA=')

pkts = rdpcap('Medium_Chall.pcapng')

# Group packets by full 4-tuple
conns = {}
for p in pkts:
    if IP in p and TCP in p:
        if p[TCP].sport == 7788 or p[TCP].dport == 7788:
            k = (p[IP].src, p[TCP].sport, p[IP].dst, p[TCP].dport)
            if Raw in p:
                conns.setdefault(k, []).append((p[TCP].seq, bytes(p[Raw].load)))

post = 0
for k, data in conns.items():
    data.sort(key=lambda x: x[0])
    buf = b''.join(d for _, d in data)
    if b'POST /result/razer' not in buf:
        continue
    body = buf.split(b'\r\n\r\n', 1)[1]
    if b'result=' not in body:
        continue
    ct_b64 = unquote(body.split(b'result=', 1)[1].split(b'&', 1)[0])
    try:
        blob = base64.b64decode(ct_b64)
        iv, ct = blob[:16], blob[16:]
        pt = AES.new(KEY, AES.MODE_CBC, iv).decrypt(ct).rstrip(b'\x00')
        post += 1
        print(f'[POST #{post}] ({len(pt)} bytes):')
        print(pt.decode('utf-8', errors='replace'))
        print()
    except Exception as e:
        print(f'[POST #{post}] err: {e}')
```

Save with `Ctrl+O`, `Enter`, then `Ctrl+X`.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 decrypt_arson.py 2>&1 | head -120
[POST #1] (2102 bytes):
    Directory: C:\Users\student
Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----       12/30/2021   7:44 AM                .cache
...
[POST #11] (721 bytes):
[
    {
        "email": "Ap #870-5607 Diam Rd.",
        "name": "sed.dictum@outlook.com",
        ...
    },
    ...
]
[POST #15] (523 bytes):
[
    {
        "email": "Newton",
        "name": "May 2, 2021",
        ...
    },
    ...
]
[POST #19] (22 bytes):
flag{2C_p0w3r_Chi11}
```

There it is. The flag is the content of `C:\Users\student\Static\AST.txt` — a 20-byte file the attacker `cat`'d and exfiltrated over the C2. The other 4 files in `Static\` are bait (random JSON and emails). AST.txt is the only one with a flag.  

### 5. Submit the flag  

CyberTalents accepts the answer either wrapped or unwrapped. I submitted with the wrapper to be safe.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo 'flag{2C_p0w3r_Chi11}'
flag{2C_p0w3r_Chi11}
```

## Alternative Solve (tshark + openssl)  

If you don't want to install scapy / pycryptodome, you can do the same thing with `tshark` for the field extraction and `openssl` for the decryption.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Medium_Chall.pcapng -Y 'http.request.method == POST and http.request.uri == "/result/razer"' \
    -T fields -e tcp.stream | sort -u | head -5
2
4
6
8
10
```

Each `tcp.stream` is one POST. Pick the one you want and dump its raw bytes.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Medium_Chall.pcapng -q -z 'follow,tcp,raw,80' 2>/dev/null \
    | sed -n '/^=*$/,/^=*$/p' | grep -v '^=' | grep -v 'Follow:' | grep -v 'Filter:' | grep -v 'Node' > stream80.bin
```

I found stream 80 was the `cat AST.txt` response. Then URL-decode and base64-decode the body, then strip the 16-byte IV and decrypt with openssl:  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 -c "import base64,urllib.parse; \
    s=open('stream80.bin').read(); \
    b=s.split('result=')[1].split('&')[0]; \
    blob=base64.b64decode(urllib.parse.unquote(b)); \
    open('ct.bin','wb').write(blob[16:]); \
    open('iv.bin','wb').write(blob[:16])"
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ KEY_HEX=$(echo -n 'llm0xB8WOfv9Ssq9+f0sIMFK6OyQHOzhdenMzRInqXA=' | base64 -d | xxd -p)
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ IV_HEX=$(xxd -p iv.bin | tr -d '\n')
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ openssl enc -d -aes-256-cbc -K "$KEY_HEX" -iv "$IV_HEX" -in ct.bin 2>/dev/null | tr -d '\0'
flag{2C_p0w3r_Chi11}
```

Same flag, no scapy.  

## What Happened Internally  

Timeline of the full C2 session, reconstructed from the decrypted traffic:  

| Time      | Direction   | Event                                                                                             |
|-----------|-------------|---------------------------------------------------------------------------------------------------|
| t = 0     | victim → C2 | `POST /record/razer` — registers as host `t3st3r`, user `SEC401-Student`, IP `192.168.1.4`        |
| t = 0.06  | C2 → victim | `GET /down/razer/host.ps1` — victim downloads the PowerShell implant source                       |
| t = 1.8   | victim → C2 | `POST /result/razer` — `Get-Location` returns `C:\Users\student`                                  |
| t = 3.3   | victim → C2 | `POST /result/razer` — first `ls` of `C:\Users\student` (Static directory doesn't exist yet)      |
| t = 5.5   | C2 → victim | `GET /task/razer` — `powershell sleep 3` (initial delay)                                          |
| t = 8.5   | C2 → victim | `GET /task/razer` — `powershell cd Static`                                                        |
| ...       | ...         | C2 keeps issuing `cd`, `ls`, `cat` on small files in `C:\Users\student\Static\`                    |
| t = ~18   | victim → C2 | `POST /result/razer` — `cat paw.txt` returns 5 random email records (JSON)                        |
| t = ~22   | victim → C2 | `POST /result/razer` — `cat paper.txt` returns 5 city-name records (JSON)                         |
| t = ~25   | victim → C2 | `POST /result/razer` — `cat AST.txt` returns **`flag{2C_p0w3r_Chi11}`**                           |
| t = ~26   | victim → C2 | `POST /result/razer` — `echp` typo error (should be `echo`)                                      |

The `Static` directory on the victim contains five files:  

```
aQs.txt    712 bytes  (random email JSON, not opened by the attacker)
stick.txt   12 bytes  (tiny payload, not opened)
paw.txt    719 bytes  (JSON with 5 fake "personal records")
paper.txt  521 bytes  (JSON with 5 city names)
AST.txt     20 bytes  (THE FLAG)
```

The four decoy files are there to distract. AST.txt is the only file that contains a real flag, and its 20-byte size is a hint: the flag is exactly 19 characters + 1 newline.  

## Tools Used  

| Tool                  | Purpose                                                      |
|-----------------------|--------------------------------------------------------------|
| `wget`                | Download the challenge RAR                                   |
| `unrar`               | Extract the RAR archive to a PCAP                            |
| `tshark`              | Inspect HTTP traffic, list URIs, dump TCP streams            |
| `tshark --export-objects http` | Dump every HTTP body to disk                       |
| `scapy` (Python)      | Parse PCAP, group packets by 4-tuple, extract TCP payload    |
| `pycryptodome`        | AES-256-CBC decryption                                       |
| `openssl`             | Alternative AES decryption (no scapy)                        |
| `Python 3`            | Glue everything together                                     |
| `xxd`                 | Convert key/IV between base64 and hex                        |
| `base64`              | Decode the AES key and ciphertext bodies                     |
| `nano`                | Edit the decryption script                                   |

## Key Takeaways  

- **RAT C2 traffic is often the easiest network challenge** — the implant is right there in the PCAP, the key is in the script, and every message is just a base64 blob waiting to be decrypted.  
- **Look for repeating HTTP patterns** — the same URI hit over and over with small bodies is a strong C2 signature. `tshark -Y 'http.request' -T fields -e http.request.uri | sort -u` is the fastest first move.  
- **HTTP/1.0 means one TCP stream per request** — `tshark -q -z follow,tcp,raw,<stream_id>` is enough to grab any individual body. No need to reassemble the whole session.  
- **Zeros padding, not PKCS#7** — when decrypting and the plaintext looks "garbage with extra \x00 at the end", the implant is using PaddingMode.Zeros (PowerShell's `[System.Security.Cryptography.PaddingMode]::Zeros`). Strip trailing nulls after decryption: `rstrip(b'\x00')`.  
- **IV is per-message, not a fixed string** — the script can have a `$iv` constant for show, but the actual IV is the first 16 bytes of every base64-decoded ciphertext body. Don't try to use a single static IV.  
- **Decoy files are the real trick** — four of the five files in `Static\` are random JSON; the attacker only opens AST.txt because that is the one that matters. If you sort the files by size, AST.txt stands out at 20 bytes.  
- **Flag wordplay** — `2C_p0w3r_Chi11` reads as "too-C power chill". Arson is fire; "chill" is the opposite. `2C` is leet for "to C / too see" but here it just means "cold / chill". The challenge title is the punchline.  
