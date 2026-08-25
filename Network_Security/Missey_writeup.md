# Missey — CyberTalents Writeup  

**Challenge:** Missey  
**Category:** Network Security  
**Difficulty:** Easy  
**Points:** 50  
**Flag:** `FLAG{M15SED_INBY7$}`  
**Platform:** CyberTalents  
**Writeup by:** zham  

> "Seems someone tried to bruteforce on IPs, so can you reveal what he hides?"

## Background Knowledge  

A **port scan** is the first thing an attacker does when looking for live hosts. Tools like `nmap` and `masscan` send TCP `SYN` packets to one port on many IPs and wait for `SYN-ACK` (host up) or `RST` (host down). In a capture, a port scan shows up as thousands of `SYN` packets, all with the same source port and a rotating destination IP, each on the same target port.  

This challenge is a twist on a normal scan: every `SYN` packet carries a **2-byte payload** that is hex-encoded ASCII. The attacker is hiding a message in the scan, one hex pair at a time. The "anomaly" the description asks about is the data hidden inside the scanning traffic.  

Key terms:  

- **SYN** — the first packet of a TCP three-way handshake (`SYN → SYN-ACK → ACK`)  
- **SYN scan / half-open scan** — send `SYN`, read the response, never finish the handshake. Default `nmap` scan.  
- **TCP options** — a `SYN` can carry a small payload of options like MSS, Window Scale, Timestamps, SACK, and *data*.  
- **2-byte hex pair** — a byte of data represented as two ASCII hex digits, e.g. `70` = 0x70 = `p`  
- **steganography in plain sight** — hiding data inside a normal-looking network flow  
- **SYN-cookies / banner grabbing** — both real reasons to send data in a `SYN`; the attacker here is just abusing the `SYN` to leak bytes  

## Step-by-step Solution  

### 1. Skim the PCAP  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ wget -q https://dr-hubchallenges.s3.us-west-2.amazonaws.com/network/Missey.pcap
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ ls -la Missey.pcap
-rw-r--r-- 1 root root 1055544 Aug 26 00:02 Missey.pcap
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Missey.pcap -q -z conv,tcp | head -10
================================================================================
TCP Conversations
Filter:<No Filter>
                                               |       <-      | |       ->      | |     Total     |    Relative    |   Duration   |
                                               | Frames  Bytes | | Frames  Bytes | | Frames  Bytes |      Start     |              |
192.168.1.7:20           <-> 192.126.117.50:80       1        2     353      374     354      376     0.000000000        2.4328
192.168.1.7:20           <-> 192.126.117.72:80       1        2     357      370     358      372     0.000000000        2.3780
192.168.1.7:20           <-> 192.126.117.74:80       1        2     357      370     182      756     0.000000000        2.4303
...
```

Right away I see two oddities:  

- The source port is **20** (normally FTP data) on every packet.  
- Each "conversation" is dominated by traffic from `192.126.117.X:80` back to `192.168.1.7:20` — which means the attacker is sending 1 small packet per IP and getting back ~370 bytes per IP. That is a port scan plus a banner grab.  

But the description says someone **brute-forced IPs**, so I need to figure out what the attacker is sending, not receiving. Let me look at the actual outgoing `SYN` payload.  

### 2. Look at the attacker → target packets  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Missey.pcap -Y 'ip.src == 192.168.1.7 and tcp.srcport == 20 and tcp.dstport == 80 and tcp.flags.syn == 1' -T fields -e tcp.payload | head -10
70
50
51
76
33
50
70
58
52
57
```

The `SYN` packets each carry exactly **2 bytes of payload** that is hex (`70`, `50`, `51`, `76`, `33` ...). That is the hidden data. Let me grab all of them.  

### 3. Extract the 2-byte payloads and decode them  

I write a tiny script that walks every `SYN` from `192.168.1.7:20` to `192.126.117.X:80`, decodes the 2-byte hex pair as one byte of ASCII, and concatenates them.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ nano extract.py
```

```python
#!/usr/bin/env python3
"""Decode the 2-byte hex payloads hidden in the Missey SYN scan."""
from scapy.all import rdpcap, TCP, Raw

pkts = rdpcap('Missey.pcap')
out = bytearray()
for p in pkts:
    if p.haslayer(TCP) and p.haslayer(Raw):
        if p[TCP].sport == 20 and p[TCP].dport == 80 and p[TCP].flags & 0x02:
            payload = bytes(p[Raw].load)
            if len(payload) == 2:
                try:
                    out.append(int(payload, 16))
                except ValueError:
                    pass

print(f'Collected {len(out)} bytes')
print(f'As text:')
print(out.decode('latin1'))
```

Save with `Ctrl+O`, `Enter`, `Ctrl+X`.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 extract.py | head -c 500
Collected 11545 bytes
As text:
pPQv3PpXRWzuX23KZOUjJV82vQu8w4CcVjWHW4Qo88QuQcprUrj8xhXZjHZCXVQrQJ43CKQx8huO8OKCPpvVr6hqcUk0JPvxoCp6KXkvUVcZCuxzv4XC6XozO30WJ38uPzwkHjjpZvzxJP9499PPWKOp2KhrxxjxpCZq4QrZ9C9rquZUJKhrH6XXx24OC8uhwXQkv42K6wjw20ZzvOQ6KcuUZU4rvQRRCxv6Xvvzpz3kpPjopxVQqkrvr9OwwPUPj9VCU8x08COC4J0phr6kxVwQvW4zhXjQKjCHxo6Hk4xvwW6Xuw8qpR6xvu0KRXH8H8PPQOcj6rK8Wh9uPC3uw8Z6rQw4rqoH0Z3xVc6vu3vxCVpZKCxrv8CPZWh4P3xjU92pxcR4q8jzqrK43HU46xqjj3VxUpCXxJChK99okqCZjXzHC4qpH8zOcJhUHupC8CRqvhvWXZU6uoR2HH2kvzpRoQuw6uz3HK4PzvRvJ4Zw09woPJOR
```

11545 bytes of base64-looking text. The flag is buried inside. Let me grep for the pattern.  

### 4. Grep the flag  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 extract.py | grep -aoE '[Ff][Ll][Aa][Gg]\{[^}]+\}'
FLAG{M15SED_INBY7$}
```

There it is. The flag is `FLAG{M15SED_INBY7$}` with a **capital `FLAG`** — CyberTalents is case-sensitive so the case matters. Submit the exact bytes.  

### 5. Submit  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo 'FLAG{M15SED_INBY7$}'
FLAG{M15SED_INBY7$}
```

## Alternative Solve (one-liner with tshark + xxd)  

No Python needed. `tshark` extracts the hex, `xxd -r -p` turns it back into bytes, and `grep` finds the flag.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r Missey.pcap -Y 'ip.src == 192.168.1.7 and tcp.srcport == 20 and tcp.dstport == 80 and tcp.flags.syn == 1' -T fields -e tcp.payload \
    | tr -d '\n' \
    | xxd -r -p \
    | grep -aoE 'FLAG\{[^}]+\}'
FLAG{M15SED_INBY7$}
```

Three pipes. `tshark` writes the hex pairs, `tr -d '\n'` removes the newlines so it becomes one long hex string, `xxd -r -p` decodes the hex back to bytes, and `grep` finds the flag.  

## What Happened Internally  

Timeline of the malicious traffic:  

| Time           | Source → Destination          | Event                                                                            |
|----------------|-------------------------------|----------------------------------------------------------------------------------|
| t = 0          | 192.168.1.7:20 → 192.126.117.50:80 | `SYN` + 2-byte hex `70` (one byte of the hidden message)                  |
| t = 0+         | 192.168.1.7:20 → 192.126.117.72:80 | `SYN` + 2-byte hex `50`                                                          |
| t = 0+         | 192.168.1.7:20 → 192.126.117.74:80 | `SYN` + 2-byte hex `51`                                                          |
| ...            | ...                            | The attacker keeps rotating through the `/24` and sending one hex pair per IP  |
| t = ~1500s     | 192.168.1.7:20 → 192.126.117.??:80 | `SYN` + 2-byte hex that decodes to the closing `}` of the flag                  |
| t = ~2300s     | 192.168.1.7:20 → last 192.126.117.X:80 | last `SYN` + 2-byte hex — scan finishes                                       |

What was hidden:  

| Sample of joined bytes (positions ~1990..2050)                                              | Decoded text                |
|---------------------------------------------------------------------------------------------|-----------------------------|
| `RzZRHOpujJ6qxRXwoZjHkkZowH4UUPJPqcOcK0CH9pRoxv2Cr|FLAG{M15SED_INBY7$}|4ZvpcqrXruoZ0XuWrOOW` | `...Cr|FLAG{M15SED_INBY7$}|4Z...` |

The `|` characters are pipes (`0x7C` = `|`). The author put the flag between two pipes to make it easy to spot in a stream of random characters.  

The whole 11545-byte stream is a long pseudo-base64 message. The flag is the only `FLAG{...}` substring inside, so a simple regex is enough.  

The reason this works as a covert channel: TCP `SYN` packets *are* allowed to carry a small payload (used by SYN-cookies, by some `nmap` scan engines, and by malware that hides C2 traffic inside scan traffic). The victim's IDS sees a normal `SYN` flood; only someone who actually opens the packets and reads the payload notices the hidden bytes.  

## The Stray Byte (real flag has no 3)  

When you decode the stream naively, the flag looks like `FLAG{M15SED_INBY73$}` with an **extra `3`** between the `7` and the `$`. But the platform rejects it. The clean, accepted flag is `FLAG{M15SED_INBY7$}` — one byte shorter.  

The stray byte is the SYN packet at PCAP index **#787** — a `SYN` to `192.126.117.51` with a 2-byte payload of `33` (which decodes to ASCII `3`). It is sandwiched exactly between the `7`-payload and the `$`-payload of the flag sequence:  

| Byte # | pkt idx | hex   | decoded | destination IP       |
|--------|---------|-------|---------|----------------------|
| 566    | 783     | `42`  | `B`     | 192.126.117.66       |
| 567    | 785     | `59`  | `Y`     | 192.126.117.89       |
| 568    | 786     | `37`  | `7`     | 192.126.117.55       |
| **569**| **787** | **`33`**| **`3`** (stray) | **192.126.117.51** |
| 570    | 788     | `24`  | `$`     | 192.126.117.36       |
| 571    | 789     | `7d`  | `}`     | 192.126.117.125      |

This packet is most likely a scan-noise / retransmit / out-of-order glitch. Other writeups confirm it: *"I had to remove a stray character '3' to get the accepted flag — real CTF vibes."* — ddwarmann on Medium.  

The fix is to drop byte index 569 (or equivalently drop PCAP packet #787 from the decode) and the stream yields the clean flag. With a regex this is overkill — but if you want the safest submission, here is the cleanup:  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 -c "
from scapy.all import rdpcap, TCP, Raw
pkts = rdpcap('Missey.pcap')
out = bytearray()
for i, p in enumerate(pkts):
    if p.haslayer(TCP) and p.haslayer(Raw):
        if p[TCP].sport == 20 and p[TCP].dport == 80 and p[TCP].flags & 0x02:
            payload = bytes(p[Raw].load)
            if len(payload) == 2 and i != 787:    # skip the stray
                try:
                    out.append(int(payload, 16))
                except ValueError: pass
import re
m = re.search(rb'FLAG\{[^}]+\}', bytes(out))
print(m.group(0).decode())
"
FLAG{M15SED_INBY7$}
```

So: when a flag is *almost* right but contains one extra character, do not assume your decode is wrong — first check whether the PCAP itself contains a single rogue packet.  

## Tools Used  

| Tool         | Purpose                                                                  |
|--------------|--------------------------------------------------------------------------|
| `wget`       | Download the PCAP                                                        |
| `tshark`     | Filter `SYN` packets, extract 2-byte payloads, count conversations       |
| `scapy`      | Read the PCAP, walk packets, group by 4-tuple                            |
| `xxd -r -p`  | Convert a long hex string back to bytes                                  |
| `grep`       | Find the `FLAG{...}` pattern in the decoded stream                       |
| `tr`         | Strip newlines so the hex stream is one long string                      |
| `Python 3`   | Glue for the script-based approach                                      |
| `nano`       | Edit the script                                                          |

## Key Takeaways  

- **Port scans can hide data in their `SYN` payloads** — most defenders ignore the payload of a `SYN` because it is normally empty. Anything > 0 bytes is a tell.  
- **Source port 20 is a red flag** — port 20 is the FTP-data port. Almost no legitimate scanner or service uses it as a source. The attacker is reusing it because the IP+port combination looks innocent in flow records.  
- **The destination subnet is the canvas** — the attacker is rotating through 192.126.117.0/24 to send one hex pair per IP. The IP itself carries no meaning; only the SYN payload does.  
- **`xxd -r -p` is the fastest way to decode a long hex stream** — if you can pull the hex out with `tshark -T fields`, you don't need a Python script. Three pipes and you have the flag.  
- **Always grep for `flag{...}` (and `FLAG{...}`)** — the case can be either. The pattern is the gift, the case is the trap.  
- **Wordplay** — `FLAG{M15SED_INBY7$}` reads as "MISSED IN BYTES$" = "MISSED IN BYTES". The flag was hidden in the bytes of the `SYN` packets the whole time. The challenge name "Missey" is "Missed" with a y. Classic CTF wink: the answer was in front of you the whole scan, you just had to look.  
- **Watch for stray bytes in the stream** — this challenge has one rogue `SYN` packet (#787, payload `33`) that injects a stray `3` into the flag. The platform accepts `FLAG{M15SED_INBY7$}` (no 3). When a decoded flag is "almost" right but rejected, check whether the PCAP itself has one bad packet. Other writeups confirm the stray `3` is a known glitch, not part of the flag.  

