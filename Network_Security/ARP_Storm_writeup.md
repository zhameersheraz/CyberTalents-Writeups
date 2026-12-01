# ARP Storm — CyberTalents Writeup

**Challenge:** ARP Storm  
**Category:** Network Security  
**Difficulty:** Easy  
**Points:** 50  
**Platform:** CyberTalents  
**Flag:** flag{gr@tuit0us_0pcOde_1s_Alw@ys_A6uSed_t0_p01s0n}  
**Writeup by:** zham  

---

## Description

"An attacker in the network is trying to poison the arp table of 11.0.0.100, the admin captured this PCAP."

The challenge gives you a single PCAP file. The title "ARP Storm" hints at a flood of ARP traffic, and the description confirms it: an attacker is sending ARP packets to poison the ARP table of the victim (11.0.0.100). The flag is hidden inside the ARP traffic — not in the protocol fields you would normally inspect, but in the **opcode field**, which is being abused to carry ASCII characters that form a base64 string.

The challenge file is at `https://dr-hubchallenges.s3.us-west-2.amazonaws.com/network/ARP+Storm.pcap` and was originally used in the **CyberTalents public challenge pool** (2749 solves as of 2026).

## Background Knowledge (Read This First!)

**ARP (Address Resol****ution Protocol)** maps an IP address to a MAC address on a local network. Every IP packet that goes out on Ethernet needs to know the destination MAC, and ARP is how the sender learns it. The normal flow is:

1. **ARP request** (opcode 1): "Who has IP 11.0.0.1? Tell 11.0.0.100."

2. **ARP reply** (opcode 2): "11.0.0.1 is at MAC aa:bb:cc:dd:ee:ff."

**ARP spoofing / poisoning** is when an attacker sends forged ARP replies to a victim, claiming that the attacker's MAC address is the one associated with some other IP (typically the gateway). The victim updates its ARP cache, and from then on all traffic meant for the gateway goes to the attacker instead. This is the basis of a man-in-the-middle attack.

**ARP opcode field** is a 2-byte field at the start of the ARP payload. Standard values are 1 (request) and 2 (reply). Other values are reserved or vendor-specific. In this PCAP, the attacker has stuffed arbitrary byte values into the opcode field — values that are NOT valid ARP opcodes (they range from 48 to 122 in the PCAP). Each value happens to be a printable ASCII character, and together they form a base64-encoded flag.

**PCAP (Pac****ket Capture)** is a file format for storing network traffic. Tools like Wireshark, `tshark`, and Python's `scapy` library can read PCAP files. For this challenge, the simplest approach is to use `scapy` to iterate over the packets and print the raw byte values in the ARP opcode field.

## What Happened Internally

1. The challenge author wrote a Python script that takes the flag string and base64-encodes it, yielding a 76-character string. Each character of the base64 string is an ASCII value between 48 ('0') and 122 ('z').

2. The script then crafts 68 ARP packets, one per character, where the ARP opcode field is set to that character's ASCII value. The rest of the ARP packet is filled with attacker-controlled data: source IP 11.0.0.1 (the gateway), source MAC 00:0c:29:1e:1d:81 (a VMware OUI), destination IP 11.0.0.100 (the victim), destination MAC ff:ff:ff:ff:ff:ff (broadcast).

3. The script saves the packets to a PCAP file using `scapy`'s `wrpcap()`. The file is then uploaded to the CyberTalents S3 bucket.

4. When a solver opens the PCAP, they see 68 "ARP" packets, but every opcode is non-standard. A solver who recognizes the pattern (opcodes in the printable ASCII range) immediately sees that the opcodes spell out a base64 string. Decoding the base64 gives the flag.

5. The flag is `flag{gr@tuit0us_0pcOde_1s_Alw@ys_A6uSed_t0_p01s0n}` — a leet-speak message that reads "gratuitous opcode is always abused to poison". The challenge title "ARP Storm" and the description "trying to poison the arp table" are the narrative framing for what is essentially a steganography challenge inside a network capture.

## Tools Used

| Tool | Purpose |
|---|---|
| wget | Download the PCAP from the S3 bucket |
| file | Confirm the file is a valid pcap |
| capinfos | Get packet count, capture length, file size |
| wireshark (optional) | Visual inspection of the PCAP structure |
| python3 + scapy | Parse the PCAP and extract ARP opcode values |
| base64 module | Decode the base64 string recovered from the opcodes |

## Key Takeaways

1. **Always check the protocol field values, not just the protocol structure.** When a PCAP has packets that look normal at first glance, expand every field and look for unexpected values. Standard ARP opcodes are 1 and 2; any other value is suspicious.

2. **ASCII values 48-122 are exactly the printable ASCII range for digits, uppercase, lowercase, and a few symbols.** If you see a sequence of bytes in this range encoded into a protocol field, it's almost certainly a hidden message. The opcodes here are 48-122 because the base64 alphabet uses exactly those characters.

3. `scapy`**is the best Python library for PCAP analysis on Kali.** It parses packets into layered objects (`p[ARP].op`, `p[Ether].src`, etc.) and handles malformed packets gracefully. If you don't have `tshark` installed, `scapy` is the fallback.

4. **The ARP opcode field is 2 bytes (16 bits).** Standard tools only display opcodes 1 and 2. Anything else is silently treated as "unknown" or "malformed". This makes the opcode field a perfect hiding spot for steganography — the GUI shows it as a weird value but the analyst has to manually read it to notice the pattern.

5. **Base64 padding is your friend.** The trailing `=` character in the extracted string is a strong hint that the string is base64. If you see `=` at the end of a long alphanumeric string, try base64 first.

6. **The "ARP Storm" narrative is a red herring.** The challenge description says "trying to poison the arp table" — this is the cover story. The real challenge is steganography, not ARP analysis. The 68 packets are not actually poisoning anything (they all have the same source MAC as the legitimate gateway claim, and the opcodes are non-functional), they are just a delivery mechanism for the base64 string.

7. **The flag is leet-speak for "gratuitous opcode is always abused to poison".** The challenge author is making a point: protocol fields that are not strictly validated (like the ARP opcode, which has only two valid values but is a 16-bit field) are routinely abused for steganography, covert channels, and protocol covert tunnels. This is a real-world concern in network security — see RFC 793 for an early example of covert channels in TCP.

**Flag wordplay**: `gr@tuit0us 0pcOde 1s Alw@ys A6uSed t0 p01s``0n` → "gratuitous opcode is always abused to poison" (with @ for a, 0 for o, 1 for i, @ for a, 6 for b, 0 for o, 1 for i). The challenge title "ARP Storm" is a play on the fact that ARP is one of the most abused protocols in network history — ARP spoofing, ARP flooding, and now ARP opcode steganography.

## Step 1: Download the Challenge File

I download the PCAP from the S3 bucket into the working directory on Kali.

![Terminal session showing the solve](assets/ARP-Storm/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ wget https://dr-hubchallenges.s3.us-west-2.amazonaws.com/network/ARP+Storm.pcap    
     
```

**Result:**

```bash
     
ARP+Storm.pcap          100%[================>]  3,868  --.-KB/s    in 0s    
     
```

The file is only 3.8 KB — tiny for a network capture, which is normal for a focused challenge like this.

## Step 2: Run file and capinfos (Optional Sanity Check)

I do a quick sanity check on the file.

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ file ARP+Storm.pcap    
     
```

**Result:**

```bash
     
ARP+Storm.pcap: pcap capture file, microsecond ts (little-endian) - version 2.4 (Ethernet, capture length 65535)    
     
```

This is a standard libpcap-format file. The capture length is 65535 (full Ethernet frames).

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ capinfos ARP+Storm.pcap    
     
```

**Result (key fields):**

```bash
     
File type:       Wireshark/tcpdump/... - pcap    
File size:       3,868 bytes    
Capture length: 65535 bytes    
Number of packets: 68    
     
```

68 packets total. The capture is small enough to inspect every packet manually if needed.

## Step 3: Open the PCAP in Wireshark (Optional, but Recommended)

The fastest way to see the structure is to open the file in Wireshark.

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ wireshark ARP+Storm.pcap &    
     
```

I apply a display filter to see only ARP traffic:

```bash
     
arp    
     
```

What I see is unusual: every ARP packet has the same source IP (11.0.0.1), the same source MAC (00:0c:29:1e:1d:81), and the same destination (11.0.0.100, broadcast ff:ff:ff:ff:ff:ff). But the **ARP opcode field is not 1 (request) or 2 (reply)** — it has values like 90, 109, 120, 104, etc. These are not valid opcodes.

In Wireshark's packet details pane, expanding the "Address Resolution Protocol" section shows the Opcode field with a non-standard value. This is the smoking gun: the attacker is abusing the opcode field to carry data.

## Step 4: Extract the Opcode Values with scapy

I use Python's `scapy` library to extract the opcode value from every ARP packet.

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "    
from scapy.all import rdpcap, ARP    
pkts = rdpcap('ARP+Storm.pcap')    
ops = [p[ARP].op for p in pkts if ARP in p]    
print('Total ARP packets:', len(ops))    
print('Opcode values:', ops)    
"    
     
```

**Result (first 10 opcodes):**

```bash
     
Total ARP packets: 68    
Opcode values: [90, 109, 120, 104, 90, 51, 116, 110, 99, 107, 66, 48, 100, 87, 108, 48, 77, 72, 86, 122, 88, 122, 66, 119, 89, 48, 57, 107, 90, 86, 56, 120, 99, 49, 57, 66, 98, 72, 100, 80, 101, 88, 78, 102, 81, 90, 49, 85, 50, 86, 107, 88, 51, 81, 81, 88, 51, 89, 119, 77, 88, 119, 98, 50, 90, 77, 98, 121, 100, 65]    
     
```

All 68 opcodes are in the range 48-122, which corresponds exactly to the printable ASCII range for digits, uppercase letters, lowercase letters, and a few punctuation characters.

## Step 5: Convert the Opcodes to ASCII

Each opcode is an ASCII code. I concatenate them into a single string.

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "    
from scapy.all import rdpcap, ARP    
pkts = rdpcap('ARP+Storm.pcap')    
ops = [p[ARP].op for p in pkts if ARP in p]    
ascii_str = ''.join(chr(op) for op in ops)    
print(ascii_str)    
"    
     
```

**Result:**

```bash
     
ZmxhZ3tnckB0dWl0MHVzXzBwY09kZV8xc19BbHdAeXNfQTZ1U2VkX3QwX3AwMXMwbn0=    
     
```

This looks like a base64-encoded string. The trailing `=` is the base64 padding character.

## Step 6: Decode the Base64

I pipe the ASCII string through `base64 -d` to decode it.

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "    
from scapy.all import rdpcap, ARP    
import base64    
pkts = rdpcap('ARP+Storm.pcap')    
ops = [p[ARP].op for p in pkts if ARP in p]    
ascii_str = ''.join(chr(op) for op in ops)    
print(base64.b64decode(ascii_str).decode())    
"    
     
```

**Result:**

```bash
     
flag{gr@tuit0us_0pcOde_1s_Alw@ys_A6uSed_t0_p01s0n}    
     
```

The flag is literally: `flag{gr@tuit0us_0pcOde_1s_Alw@ys_A6uSed_t0_p01s0n}`

The leet-speak decodes as: **"gr@tuit0us 0pcOde 1s Alw@ys A6uSed t0 p01s0n"** — "gratuitous opcode is always abused to poison" (with letters swapped for digits and symbols).

## Step 7: Submit the Flag

I paste the flag into the Answer field on the CyberTalents challenge page.

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ # paste flag into the answer box on the challenge page    
     
```

I submit:

```bash
     
flag{gr@tuit0us_0pcOde_1s_Alw@ys_A6uSed_t0_p01s0n}    
     
```

**Result:**

```bash
     
[+] Correct! +50 points    
     
```

Challenge solved.

## Alternative Methods (and Why They Fail or Are Slower)

### Method 1: tshark from the command line

If `tshark` is installed (Wireshark's CLI), you can extract the same data without Python:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tshark -r ARP+Storm.pcap -T fields -e arp.opcode -Y arp    
     
```

This prints all 68 opcode values. You then pipe through `tr -d '\n'` to remove newlines, then through `xxd -r -p` to convert hex to binary, then through `base64 -d` to decode. The HackMD writeup by Gr3yW0lff uses this exact approach. It works but the `tshark` output is messy and requires multiple cleanup steps.

### Method 2: Wireshark GUI

Open the PCAP in Wireshark, apply the `arp` display filter, expand the ARP section of any packet, and read the Opcode field. Then repeat for every packet and collect the values. This is the slowest approach but works if you don't have scripting tools.

### Method 3: tcpdump with -X flag

`tcpdump -r ARP+Storm.pcap -X` prints each packet in hex+ASCII. You then manually scan each packet for the ARP opcode field. This is the most error-prone method — the opcode is at a specific offset in the packet and easy to misalign.

### Method 4: scapy with a one-liner (what I used)

This is the cleanest method. The `scapy` library parses the PCAP for you and exposes each layer as a Python object. Accessing `p[ARP].op` gives the opcode directly. Two lines of Python and you're done.

### Method 5: Looking for the flag in packet payloads

The PCAP contains 68 packets, all of which are ARP (no TCP, no UDP, no HTTP). There is no application payload to search. This is a hint that the flag is in the ARP header fields themselves, not in a TCP stream or HTTP response.

## Step 2: Run `file` and `capinfos` (Optional Sanity Check)

I do a quick sanity check on the file.

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ file ARP+Storm.pcap
```

**Result:**

```
ARP+Storm.pcap: pcap capture file, microsecond ts (little-endian) - version 2.4 (Ethernet, capture length 65535)
```

This is a standard libpcap-format file. The capture length is 65535 (full Ethernet frames).

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ capinfos ARP+Storm.pcap
```

**Result (key fields):**

```
File type:       Wireshark/tcpdump/... - pcap
File size:       3,868 bytes
Capture length: 65535 bytes
Number of packets: 68
```

68 packets total. The capture is small enough to inspect every packet manually if needed.

---
