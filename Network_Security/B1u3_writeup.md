# B1u3 — CyberTalents Writeup  

**Challenge:** B1u3  
**Category:** Forensics  
**Difficulty:** Medium  
**Points:** 100  
**Flag:** `Flag{1_C4n_4nalyze_Blu3Tt0Oh_Tr4ff1c5}`  
**Platform:** CyberTalents  
**Writeup by:** zham  

> "I just connected my devices and things started to come and go."

## Background Knowledge  

**Bluetooth HCI** (Host Controller Interface) is the command-and-event channel between a host's Bluetooth stack and the radio chip. Wireshark captures HCI traffic as a `.pcapng` with `HCI_PHDR_Hdr` as the link layer. On top of HCI comes **ACL data** (asynchronous connection-oriented logical transport), then **L2CAP** (Logical Link Control and Adaptation), then **RFCOMM** (serial-cable emulation) or **L2CAP** itself carrying **OBEX** (Object Exchange — the Bluetooth file transfer protocol).  

The challenge title **B1u3** is "Blue" with `1` for `l` (the same trick as `3` for `e`, `4` for `a`, etc.). The description "things started to come and go" is a hint that something was sent across the link — and OBEX is exactly the protocol that pushes files between paired devices.  

Key terms:  

- **HCI Command / Event / ACL Data** — three flavors of Bluetooth traffic in a pcap  
- **L2CAP** — multiplexes multiple channels over a single ACL link  
- **OBEX** — Object Exchange, the file/object push protocol used by Bluetooth "Send file"  
- **OBEX headers** — 2-byte ID + 2-byte length + value (0x48 is "Body" or similar data, 0x30 is "Name" or "Type")  
- **stego-by-packet** — sending one character per packet, common in CTF forensics  
- **tshark** — the Wireshark CLI, also works for Bluetooth captures  

## Step-by-step Solution  

### 1. Grab the file and extract the archive  

The file is a `.7z` archive. `WinRAR` on the box can open it.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ wget -q https://dr-hubchallenges.s3.us-west-2.amazonaws.com/forensics/B1u3.7z
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ 7z x B1u3.7z

7-Zip 23.01 ... (c) Igor Pavlov ...

Extracting archive: B1u3.7z
--
Path = B1u3.7z
Type = 7z
Physical Size = 8438

--
Span     Size  Date   Time   Name
---------------------------------------
     46260  2024-XX-XX  XX:XX  B1u3.pcapng
---------------------------------------
```

The extracted file is `B1u3.pcapng` (46 KB) — a Bluetooth pcap.  

### 2. Skim the PCAP  

All 721 packets are Bluetooth HCI. The L2CAP layer opens a few channels, then OBEX traffic starts flowing. The interesting packets are ACL-data frames that carry OBEX Put/Get operations.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r B1u3.pcapng -Y 'btobex' -T fields -e frame.number | wc -l
38
```

Exactly 38 packets carry OBEX payloads. That number is the flag length.  

### 3. Look at one OBEX packet  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r B1u3.pcapng -Y 'frame.number == 407' -V | head -50
...
Frame 407: 34 bytes on wire
Bluetooth
    HCI_PHDR
    ACL Data
        L2CAP
            OBEX
                Put request, Final
                    Headers
                        Count: 0x30 (0)               ← 1-digit index "0"
                        Name: "."
                        Body: F                        ← first flag char
```

The OBEX packet carries a **Count** header with value `0x30` (ASCII `0`) and a **Body** header with value `F`. The Count tells us "this is packet #0" and the Body holds the character.  

### 4. Extract every flag char  

A small Python script walks every OBEX packet, reads the Count value (1 or 2 ASCII digits), and pulls the matching Body byte. Save the file with `nano`:  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ nano extract.py
```

```python
#!/usr/bin/env python3
"""Read every OBEX packet and pull (index, char) pairs from Count + Body."""
from scapy.all import rdpcap, Raw

pkts = rdpcap('B1u3.pcapng', count=700)
flag = {}

for i, p in enumerate(pkts):
    if Raw in p:
        payload = bytes(p[Raw].load)

        # 1-digit indices (0..9) live in a 34-byte packet
        # 0x0b 0x00 <digit> 0x00 ......... 0x48 0x00 0x04 <char> 0x?? 0x??
        if len(payload) == 34 and payload[14] == 0x0b and payload[15] == 0x00:
            d = payload[16]
            if 0x30 <= d <= 0x39 and payload[17] == 0x00:
                if payload[28] == 0x48 and payload[29] == 0x00 and payload[30] == 0x04:
                    flag[d - 0x30] = chr(payload[31])

        # 2-digit indices (10..37) live in a 36-byte packet
        # 0x0d 0x00 <d1> 0x00 <d2> 0x00 ... 0x48 0x00 0x04 <char>
        if len(payload) == 36 and payload[14] == 0x0d and payload[15] == 0x00:
            d1 = payload[16]
            d2 = payload[18]
            if (0x30 <= d1 <= 0x39 and payload[17] == 0x00 and
                0x30 <= d2 <= 0x39 and payload[19] == 0x00):
                if payload[30] == 0x48 and payload[31] == 0x00 and payload[32] == 0x04:
                    flag[(d1 - 0x30) * 10 + (d2 - 0x30)] = chr(payload[33])

print(''.join(flag[k] for k in sorted(flag)))
```

Save with `Ctrl+O`, `Enter`, `Ctrl+X`. Run:  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 extract.py
Flag{1_C4n_4nalyze_Blu3Tt0Oh_Tr4ff1c5}
```

The flag is `Flag{1_C4n_4nalyze_Blu3Tt0Oh_Tr4ff1c5}`. CyberTalents is case-sensitive, submit it as-is.  

## Alternative Solve (tshark + grep)  

If you want to stay on the command line without any Python:  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r B1u3.pcapng -Y 'btobex' -T fields -e btobex.opcode -e btobex.count_value -e btobex.body_data 2>/dev/null
0x02 (Put) 0  F
0x02 (Put) 1  l
0x02 (Put) 2  a
0x02 (Put) 3  g
0x02 (Put) 4  {
0x02 (Put) 5  1
0x02 (Put) 6  _
0x02 (Put) 7  C
0x02 (Put) 8  4
0x02 (Put) 9  n
0x02 (Put) 10 _
0x02 (Put) 11 4
0x02 (Put) 12 n
0x02 (Put) 13 a
...
```

Pipe to awk:  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r B1u3.pcapng -Y 'btobex' -T fields -e btobex.count_value -e btobex.body_data 2>/dev/null \
    | awk '{ printf "%s", $2 }'
Flag{1_C4n_4nalyze_Blu3Tt0Oh_Tr4ff1c5}
```

Same answer, no Python. `tshark` natively understands the OBEX headers.  

## What Happened Internally  

Bluetooth traffic in the PCAP, in order:  

| Time  | Frame | Event                                                                                            |
|-------|-------|--------------------------------------------------------------------------------------------------|
| t=0   | 1     | First HCI event — host wakes up                                                                  |
| t=+   | 1-2   | `HCI_Cmd_Accept_Connection_Request` — accept an incoming pairing                                  |
| t=+   | 5     | `HCI_Event_Connection_Complete` — ACL link established                                           |
| t=+   | 6-13  | L2CAP info request / response, read remote features                                              |
| t=+   | 14-19 | `HCI_Cmd_Remote_Name_Request` → "BugzzZ"                                                         |
| t=+   | 30-40 | SDP (Service Discovery Protocol) query — find the OBEX Object Push profile                       |
| t=+   | 90+  | RFCOMM channel open, Hands-Free AT commands                                                      |
| t=+   | 400+ | OBEX `Put` operations start — one character per packet, with `Count` header as the index        |
| t=end | 632   | Last OBEX packet — index 37 (the closing `}`)                                                    |
| t=+   | 633+ | Bluetooth ACL teardown                                                                          |

The remote device name in the PCAP is **"BugzzZ"** (frame 667) — a friendly name the user gave the paired device.  

The two OBEX packet formats, side by side:  

| Format | Length | Index field                          | Marker               | Flag char |
|--------|--------|--------------------------------------|----------------------|-----------|
| 1-digit | 34    | `0x0b 0x00 <digit> 0x00` (offset 14)   | `0x48 0x00 0x04` (28)  | payload[31] |
| 2-digit | 36    | `0x0d 0x00 <d1> 0x00 <d2> 0x00` (14) | `0x48 0x00 0x04` (30)  | payload[33] |

The first 10 chars (indices 0-9) fit in one OBEX byte; chars 10-37 need two bytes for the index. The author was nice and aligned the body so that `payload[31]` is the flag char for 1-digit and `payload[33]` for 2-digit.  

Reconstructed flag, in order:  

```
0  F        10 _        20 l        30 r
1  l        11 4        21 u        31 4
2  a        12 n        22 3        32 f
3  g        13 a        23 T        33 f
4  {        14 l        24 t        34 1
5  1        15 y        25 0        35 c
6  _        16 z        26 O        36 5
7  C        17 e        27 h        37 }
8  4        18 _        28 _
9  n        19 B        29 T
```

Joined: **`Flag{1_C4n_4nalyze_Blu3Tt0Oh_Tr4ff1c5}`**  

## Tools Used  

| Tool         | Purpose                                                                  |
|--------------|--------------------------------------------------------------------------|
| `wget`       | Download the challenge archive                                           |
| `7z` / `WinRAR` | Extract `.7z`                                                          |
| `tshark`     | Filter by `btobex`, dump Count + Body fields                            |
| `scapy`      | Walk every packet, extract OBEX payload bytes                            |
| `Python 3`   | Glue for the scripted approach                                          |
| `nano`       | Edit the script                                                          |

## Key Takeaways  

- **Bluetooth captures are still PCAPs** — `tshark` decodes HCI / L2CAP / OBEX / RFCOMM out of the box. The `btobex` filter is the fast path.  
- **OBEX `Count` headers are a free index** — every OBEX Put/Get carries a sequence number. If the values are 0, 1, 2, …, 37, you have an in-band ordering.  
- **Index length matters** — 1-digit indices fit in one byte (`0x0b` OBEX header), 2-digit indices need two (`0x0d`). The payload length changes too (34 vs 36 bytes). Always check the size before assuming an offset.  
- **One char per packet is a classic CTF trick** — the answer is "reconstruct from 38 packets". Resist the urge to look for a single packet that contains the whole flag.  
- **`tshark -T fields -e btobex.count_value -e btobex.body_data` is the one-liner** — no need to write Python for a clean OBEX pcap.  
- **Wordplay** — `1_C4n_4nalyze_Blu3Tt0Oh_Tr4ff1c5` reads "I Can Analyze Bluetooth Traffic" in leet. The challenge name **B1u3** itself is "Blue" with `1` for `l`. The whole flag is a love letter to Wireshark / tshark.  
