# Cypher Anxiety — CyberTalents Writeup

**Challenge:** Cypher Anxiety  
**Category:** Digital Forensics  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 3495  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** 3beef06be834f3151309037dde4714ec  

---

## Description

*"An image was leaked from a babies store. the manager is so annoyed because he needs to identify the image to fire charges against the responsible employee. the key is the md5 of the image"*

**FLAG Format:** MD5 hash of the leaked image

## Solution

### Step 1: Unzip the Archive

![Terminal session showing the solve](assets/Cypher-Anxiety/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ unzip find+the+image.zip    
Archive:  find+the+image.zip    
  inflating: find the image.pcap    
  inflating: __MACOSX/._find the image.pcap    
     
```

We now have `find the image.pcap` — a network packet capture to analyze.

### Step 2: Initial Recon — Run exiftool & Check File Type

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ exiftool find+the+image.zip    
ExifTool Version Number         : 13.50    
File Name                       : find+the+image.zip    
File Type                       : ZIP    
Zip Compression                 : Deflated    
Zip Uncompressed Size           : 2685671    
Zip File Name                   : find the image.pcap    
     
```

The zip holds a single `.pcap` file. Let's open it.

### Step 3: Open the PCAP in Wireshark

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ wireshark "find the image.pcap" &    
     
```

In Wireshark, immediately check **Statistics → Protocol Hierarchy** to get a bird's-eye view of what's in the capture.

You'll notice:

- **TCP traffic on port 5050** — this is **Yahoo Messenger** (an old IM chat protocol)
- **TCP traffic on port 7070** — custom/unknown (suspicious!)
- **TLS traffic on port 443** — encrypted HTTPS to Google servers (not relevant here)
The **"Data"** row in the hierarchy is the key clue — ~120KB of raw TCP payload that Wireshark can't identify as any known protocol. Twofish-encrypted data looks like random noise, so Wireshark just labels it "Data". That's our cryptcat stream.

### Step 4: Read the Chat on Port 5050

Filter by port 5050 in Wireshark:

```bash
     
tcp.port == 5050    
     
```

Right-click any packet → **Follow → TCP Stream**. The chat conversation is revealed in plaintext:

```bash
     
[192.168.1.6]  → Hey bro    
[192.168.1.100] → Sup supp, are we ready    
[192.168.1.6]  → yeah, u got the files?    
[192.168.1.100] → yes but i think the channel is not secured    
[192.168.1.100] → the UTM will block the file transfer as the DLP module is active    
[192.168.1.6]  → ok we can use cryptcat    
[192.168.1.100] → ok what the password then    
[192.168.1.6]  → let it be P@ssawordaya    
[192.168.1.100] → hhh, ok    
[192.168.1.6]  → listen on 7070 and ill send you the file , bye    
[192.168.1.100] → bye    
     
```

**Key findings from the chat:**

- They are using **Cryptcat** (netcat with Twofish encryption)
- Password: **`P@ssawordaya`**
- Port: **`7070`**
- `192.168.1.100` is the **listener** (receiver)
- `192.168.1.6` is the **sender** (encrypted the image and sent it)
Or do it on the command line using `tcpflow`:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tcpflow -r "find the image.pcap" -o tcpflow_out    
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cat tcpflow_out/192.168.001.006.65199-192.168.001.100.05050    
Hey bro    
yeah, u got the files?    
ok we can use cryptcat    
ok what the password then    
hhh, ok    
listen on 7070 and ill send you the file , bye    
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cat tcpflow_out/192.168.001.100.05050-192.168.001.006.65199    
Sup supp, are we ready    
yes but i think the channel is not secured    
the UTM will block the file transfer as the DLP module is active    
let it be P@ssawordaya    
bye    
     
```

### Step 5: Extract the Encrypted Data Stream (Port 7070)

The encrypted image was sent from `192.168.1.6:65253` → `192.168.1.100:7070`. `tcpflow` already extracted it:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ ls -lh tcpflow_out/    
-rw-r--r-- 1 zham zham 115K  192.168.001.006.65253-192.168.001.100.07070    
-rw-r--r-- 1 zham zham  135  192.168.001.006.65199-192.168.001.100.05050    
-rw-r--r-- 1 zham zham  158  192.168.001.100.05050-192.168.001.006.65199    
     
```

The ~115KB file is our encrypted image. Save it:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cp tcpflow_out/192.168.001.006.65253-192.168.001.100.07070 encrypted.bin    
     
```

### Step 6: Decrypt with Cryptcat

**What is Cryptcat?**
Cryptcat is a version of netcat that encrypts its data using the **Twofish** symmetric cipher. The key is derived from a password using MD5. It's designed for simple encrypted file transfer over TCP.

Install cryptcat on Kali (if not already installed):

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ sudo apt install cryptcat -y    
     
```

Now decrypt. Since `192.168.1.100` was **listening** on 7070, it would have run:

```bash
     
cryptcat -l -p 7070 -k P@ssawordaya > image.jpg    
     
```

And `192.168.1.6` (the sender) ran:

```bash
     
cryptcat 192.168.1.100 7070 -k P@ssawordaya < image.jpg    
     
```

To replay and decrypt the extracted stream, pipe the encrypted binary through cryptcat's decryption:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cat encrypted.bin | cryptcat -k P@ssawordaya > image.jpg    
     
```

Or use a listener/sender pair locally:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cryptcat -l -p 9999 -k P@ssawordaya > image.jpg &    
[1] 1337    
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cat encrypted.bin | nc 127.0.0.1 9999    
     
```

Either way, `image.jpg` is now the decrypted image file.

Verify it's a valid image:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ file image.jpg    
image.jpg: JPEG image data, JFIF standard 1.01    
     
```

### Step 7: Get the Flag — MD5 of the Image

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ md5sum image.jpg    
3beef06be834f3151309037dde4714ec  image.jpg    
     
```

That's our flag!

## Key Takeaways

- **Port 5050** = Yahoo Messenger — old IM protocol, sends messages in **plaintext**. Anyone sniffing the network can read your chat.
- **Cryptcat** encrypts the payload with Twofish, but the **password was sent in the chat in plaintext** — completely defeating the security. An attacker who captures both streams can decrypt everything.
- **Lesson:** Encrypting the data channel is useless if the encryption key is shared over an unencrypted channel. Key exchange must also be secure.
- **Tools used:** `unzip`, `Wireshark`, `tcpflow`, `cryptcat`, `md5sum`

## Files Given

- `find+the+image.zip` — contains `find the image.pcap`

## Alternative Method: Wireshark Export Only (No Terminal)

If you prefer to stay in Wireshark without using tcpflow:

1. Filter: `tcp.port == 7070`

2. Right-click a packet → **Follow → TCP Stream**

3. Change the dropdown from "ASCII" to **"Raw"**

4. Click **Save As** → save as `encrypted.bin`

5. Then decrypt with cryptcat as shown above and run `md5sum`

## Summary of Commands (Quick Reference)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ unzip find+the+image.zip    
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ tcpflow -r "find the image.pcap" -o tcpflow_out    
     
# Read the chat — reveals: cryptcat, password=P@ssawordaya, port=7070    
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cat tcpflow_out/192.168.001.006.65199-192.168.001.100.05050    
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cat tcpflow_out/192.168.001.100.05050-192.168.001.006.65199    
     
# Decrypt cryptcat stream    
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ cat tcpflow_out/192.168.001.006.65253-192.168.001.100.07070 | cryptcat -k P@ssawordaya > image.jpg    
     
# Get the flag    
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ md5sum image.jpg    
3beef06be834f3151309037dde4714ec  image.jpg    
     
```
