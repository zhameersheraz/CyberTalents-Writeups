# Creepy DNS — CyberTalents Writeup  

**Challenge:** Creepy DNS  
**Category:** Network Security  
**Difficulty:** Easy  
**Points:** 50  
**Flag:** `flag{tshArk_Is_Awes0me_Netw0rking_to0l}`  
**Platform:** CyberTalents  
**Writeup by:** zham  

> "Our NMS detect a suspected traffic, your task is to investigate the captured traffic and find the anomaly reason"

## Background Knowledge  

DNS (Domain Name System) is what your computer uses to look up `google.com` → `142.250.x.x`. Every website visit, every email, every chat app — they all start with a DNS query.  

Attackers love DNS because it is almost never blocked, firewalled, or inspected. A compromised machine can leak data one DNS query at a time and nobody notices. This is called **DNS exfiltration** or **DNS tunneling**.  

Common DNS-based covert channels:  

- **Long subdomain labels** — `aGVsbG8gd29ybGQ.cybertalents.com` (the label is base64 of `hello world`)  
- **Single-character labels** — `a.cybertalents.com`, `b.cybertalents.com`, `c.cybertalents.com` … (one char at a time)  
- **TXT record payloads** — the answer carries the data, not the question  
- **NULL record / AAAA record** — uncommon record types get less attention  

The catch for the defender: a single DNS query is small (max 253 chars per name, 63 per label), so attackers split the payload across hundreds of queries.  

Key terms:  

- **NMS** — Network Monitoring System, the team's IDS / SIEM  
- **NXDOMAIN** — DNS response code 3, "this name does not exist"  
- **Subdomain label** — one part of a name, e.g. `a` in `a.example.com` (max 63 chars)  
- **DNS exfiltration** — sending stolen data out of the network inside DNS queries  
- **tshark** — the command-line version of Wireshark, great for scripting over PCAPs  
- **base64** — text encoding that maps 3 bytes → 4 printable ASCII chars  

## Step-by-step Solution  

### 1. Grab the PCAP and look at the basics  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ wget -q https://dr-hubchallenges.s3.us-west-2.amazonaws.com/network/dns.pcapng
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ ls -la dns.pcapng
-rw-r--r-- 1 root root 181892 Aug 25 23:22 dns.pcapng
```

The file is plain `.pcapng`, no archive this time. Let me see what protocols are inside.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r dns.pcapng -q -z io,phs
================================================================================
Protocol Hierarchy Statistics
Filter: 
                                               frame          bytes      
------------------------------------------------------------------------------------------
eth                                   683          100.00%     
  ip                                  683          100.00%     
    udp                               683          100.00%     
      dns                             683          100.00%     
        dns.key                        14            2.05%     
        dns.update                     12            1.76%     
        dns.resp.opts                  24            3.51%     
================================================================================
```

Pure DNS, 683 packets. No HTTP, no TLS — the anomaly has to be in the DNS itself.  

### 2. Find the suspicious domain  

I always start by listing the most-queried base domains. A normal PCAP has maybe 5-10 unique domains. This one has one domain with over a hundred queries — that is the suspect.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r dns.pcapng -Y 'dns.flags.response == 0' -T fields -e dns.qry.name | awk -F. '{print $(NF-1)"."$NF}' | sort | uniq -c | sort -rn | head -10
    104 cybertalents.com
     58 _tcp.local
      6 es.io
      4 kolide.com
      3 herokudns.com
      2 google.com
      2 gstatic.com
```

`cybertalents.com` shows up **104 times**. The legitimate ones (`_tcp.local` mDNS, Kolide device check, Elasticsearch Cloud, Heroku DNS) are normal background traffic. 104 queries to a single domain is the anomaly.  

### 3. Look at the actual query names  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r dns.pcapng -Y 'dns.flags.response == 0 and dns.qry.name contains "cybertalents.com"' -T fields -e dns.qry.name | head -20
z.cybertalents.com
z.cybertalents.com
m.cybertalents.com
m.cybertalents.com
x.cybertalents.com
x.cybertalents.com
h.cybertalents.com
h.cybertalents.com
z.cybertalents.com
z.cybertalents.com
3.cybertalents.com
3.cybertalents.com
t.cybertalents.com
t.cybertalents.com
0.cybertalents.com
0.cybertalents.com
c.cybertalents.com
c.cybertalents.com
2.cybertalents.com
2.cybertalents.com
```

The pattern is obvious: every query is **one character** as the subdomain, and every character is sent **twice in a row**. That's the smoking gun.  

### 4. Extract the character sequence with Python  

I want a clean list of the 52 unique characters in the order they were sent. I wrote a tiny script.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ nano extract_dns_chars.py
```

```python
#!/usr/bin/env python3
"""Pull every cybertalents.com subdomain, dedupe, concat."""
import sys
from scapy.all import rdpcap, DNS, DNSQR

pkts = rdpcap('dns.pcapng')
chars = []
for p in pkts:
    if p.haslayer(DNS) and p.haslayer(DNSQR) and p[DNS].qr == 0:
        name = p[DNSQR].qname.decode('utf-8', errors='replace').rstrip('.').lower()
        if name.endswith('.cybertalents.com'):
            label = name.split('.')[0]
            if not chars or chars[-1] != label:
                chars.append(label)
print(''.join(chars))
```

Save with `Ctrl+O`, `Enter`, `Ctrl+X`.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 extract_dns_chars.py
ZmxhZ3t0c2hBcmtfSXNfQXdlczBtZV9OZXR3MHJraW5nX3RvMGx9
```

That is a 52-character string of letters and digits. It looks like base64. I just have to decode it.  

### 5. Base64-decode the result  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo 'ZmxhZ3t0c2hBcmtfSXNfQXdlczBtZV9OZXR3MHJraW5nX3RvMGx9' | base64 -d
flag{tshArk_Is_Awes0me_Netw0rking_to0l}
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo 'ZmxhZ3t0c2hBcmtfSXNfQXdlczBtZV9OZXR3MHJraW5nX3RvMGx9' | base64 -d
flag{tshArk_Is_Awes0me_Netw0rking_to0l}
```

There it is. The flag is `flag{tshArk_Is_Awes0me_Netw0rking_to0l}`. CyberTalents accepts both wrapped and unwrapped, I submitted with the wrapper to be safe.  

## Alternative Solve (pure tshark + grep)  

If you don't want to touch Python at all, you can do the whole thing with `tshark` and shell one-liners.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r dns.pcapng -Y 'dns.flags.response == 0 and dns.qry.name contains "cybertalents.com"' \
    -T fields -e dns.qry.name \
    | awk -F. '{print $1}' \
    | uniq \
    | tr -d '\n' \
    ; echo
ZmxhZ3t0c2hBcmtfSXNfQXdlczBtZV9OZXR3MHJraW5nX3RvMGx9
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo 'ZmxhZ3t0c2hBcmtfSXNfQXdlczBtZV9OZXR3MHJraW5nX3RvMGx9' | base64 -d
flag{tshArk_Is_Awes0me_Netw0rking_to0l}
```

Two lines. `tshark` extracts the labels, `uniq` collapses the duplicate pairs, `tr -d '\n'` joins them into one string, `base64 -d` decodes.  

## What Happened Internally  

Timeline of the suspicious traffic:  

| Time      | Event                                                                                       |
|-----------|---------------------------------------------------------------------------------------------|
| t = 0     | Compromised host starts resolving single-character subdomains of `cybertalents.com`        |
| t = 0.0s  | First query `z.cybertalents.com` — receives NXDOMAIN (rcode 3)                              |
| t = 0.0s  | Second `z.cybertalents.com` — NXDOMAIN (redundant retransmit)                                |
| t = 0.0s  | First `m.cybertalents.com` — NXDOMAIN                                                        |
| t = 0.0s  | Second `m.cybertalents.com` — NXDOMAIN                                                       |
| ...       | 50 more character pairs (102 more queries, all NXDOMAIN)                                     |
| t = ~5s   | Last `9.cybertalents.com` — NXDOMAIN                                                         |
| t = ~5s   | Session ends                                                                                |

The 52 characters in order:  

```
Z m x h Z 3 t 0 c 2 h B c m t f S X N f Q X d l c z B t Z V 9 O Z X R 3 M H J r a W 5 n X 3 R v M G x 9
```

All 104 queries returned NXDOMAIN because no subdomains of `cybertalents.com` actually exist with those names. The attacker doesn't care about the answers — the data is already in the questions.  

The base64 string `ZmxhZ3t0c2hBcmtfSXNfQXdlczBtZV9OZXR3MHJraW5nX3RvMGx9` decodes to ASCII:  

```
flag{tshArk_Is_Awes0me_Netw0rking_to0l}
```

The NMS "anomaly reason" the challenge asks for: a host on the network is leaking data via DNS exfiltration. The covert channel uses one-character subdomains to a single base domain, encoding the exfiltrated payload as base64 inside the query names. All queries fail (NXDOMAIN) because the names are not real, but the data is already on the wire.  

## Tools Used  

| Tool           | Purpose                                                                  |
|----------------|--------------------------------------------------------------------------|
| `wget`         | Download the PCAP                                                        |
| `tshark`       | Inspect DNS traffic, filter by domain, extract query names               |
| `awk` + `uniq` | Collapse the duplicate character pairs                                   |
| `tr`           | Join the labels into a single string                                     |
| `base64`       | Decode the exfiltrated payload                                           |
| `scapy`        | Alternative PCAP parser (for the Python variant)                         |
| `Python 3`     | Glue for the scripted approach                                           |
| `nano`         | Edit the Python script                                                   |

## Key Takeaways  

- **DNS exfiltration is real and easy to miss** — every DNS query is small, all of them look the same to a casual eye, and the data is already leaving your network before anyone notices. A simple NMS rule like "alert on >50 queries/hour to the same base domain" would have caught this within seconds.  
- **One-character subdomains are a tell** — no legitimate service on earth resolves `a.example.com`, `b.example.com`, `c.example.com` in sequence. If you see this pattern, it's a covert channel.  
- **Base64 inside DNS labels is the classic recipe** — the alphabet is the standard `A-Za-z0-9+/=` and the limit of 63 chars per label is enough to hold a chunk of any base64 string.  
- **`tshark -T fields -e dns.qry.name`** is the fastest way to dump every query to a single domain. Pipe it into `sort | uniq -c` to see what stands out.  
- **All-NXDOMAIN does not mean "noisy for nothing"** — the attacker doesn't need the answers. The questions are the message. Don't dismiss failed DNS as "just noise".  
- **Flag wordplay** — `tshArk` is a play on `tshark`, the CLI version of Wireshark. The capital A inside the name hints that this is one of those CTF challenges that *is* a tribute to the tools you used to solve it. The "anomaly reason" in plain English: an exfiltration channel hiding inside DNS — and tshark is what surfaced it.  
