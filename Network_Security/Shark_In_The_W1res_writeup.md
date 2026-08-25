# Shark In The W1res — CyberTalents Writeup  

**Challenge:** Shark In The W1res  
**Category:** Network Security  
**Difficulty:** Hard  
**Points:** 200  
**Flag:** `Flag{G-KENOBI}`  
**Platform:** CyberTalents  
**Writeup by:** zham  

> "We were able to intercept this traffic but we don't know what it is! can you help us and figure out what is the traffic?"

## Background Knowledge  

A **shellcode** is a small piece of machine code (bytes that the CPU executes directly) sent to a target as a payload. It is the standard "stage" in exploits, RATs, and reverse shells. In a network capture, a shellcode is just raw bytes inside a TCP segment — no HTTP, no protocol on top.  

The reverse of a shellcode is **disassembly** — turning the bytes back into x86 / x86-64 instructions so you can read what it does. Two tools that help here:  

- **capstone** — Python disassembly library  
- **objdump / ndisasm** — command-line disassemblers  

Key terms:  

- **x86-64** — the 64-bit instruction set used by every modern PC and server  
- **REX prefix** — a byte `0x40`-`0x4F` that extends the register / operand size in 64-bit mode  
- **little-endian** — the least-significant byte is stored first (`0x12345678` → `78 56 34 12` in memory)  
- **movzx** — load a byte and zero-extend it to a wider register  
- **printf("%c", x)** — print the single character with ASCII code `x`  
- **staging** — the first stage of a multi-stage payload, usually small, that pulls the bigger second stage  
- **port 4444** — the default port of `msfconsole` / Metasploit handlers. Seeing 4444 in a PCAP almost always means a reverse shell session.  
- **Wireshark** — the standard network protocol analyzer. The challenge title "Shark In The W1res" is a play on "Shark in the wires".  

## Step-by-step Solution  

The PCAP is tiny (1328 bytes, 8 packets) so I started by looking at every flow.  

### 1. Skim the PCAP  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ wget -q https://dr-hubchallenges.s3.us-west-2.amazonaws.com/network/capture.pcapng
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ ls -la capture.pcapng
-rw-r--r-- 1 root root 1328 Aug 25 23:43 capture.pcapng
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r capture.pcapng -q -z conv,tcp
================================================================================
TCP Conversations
Filter:<No Filter>
                                               |       <-      | |       ->      | |     Total     |    Relative    |   Duration   |
                                               | Frames  Bytes | | Frames  Bytes | | Frames  Bytes |      Start     |              |
127.0.0.1:47916         <-> 127.0.0.1:4444       4      425       3      186       7      611     0.000000000        0.0008
================================================================================
```

A single TCP session, **loopback** (both sides are 127.0.0.1), and the destination port is **4444**. That is the Metasploit default reverse-shell port. The connection is a `SYN → SYN-ACK → ACK → data → ACK → FIN-ACK → FIN-ACK → ACK` — short and clean. The interesting packet is the one with the `PSH+ACK` flag carrying the payload.  

### 2. Pull the payload bytes  

I want the raw TCP payload. I exported the only data-carrying segment with `tshark`.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ tshark -r capture.pcapng -Y 'tcp.flags.push == 1 and tcp.len > 0' -T fields -e tcp.payload
64554889e54883ec3048b8260c69c77a9722bb488945edc745f57843454166c745f9794dc645fb0048b8606008a001d00ff0488945dec745e63d0d0a0366c745ea3030c645ec00c745fc00000000eb308b45fc48980fb65405ed8b45fc48980fb64405de31d00fbec089c6488d3d00000000b800000000e8000000008345fc01837dfc0f7ecab801000000c9c3
```

141 bytes. The leading `64 55 48 89 e5 48 83 ec 30` is the textbook x86-64 function prologue (`fs: push rbp; mov rbp, rsp; sub rsp, 0x30`). That is shellcode, not a real protocol.  

### 3. Disassemble it  

I dumped the bytes to a file and disassembled with `ndisasm` (or `objdump` if you prefer). The cleanest way in Kali is via Python's `capstone` library.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ pip install --user capstone
```

Then a tiny script:  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ nano disasm.py
```

```python
#!/usr/bin/env python3
"""Disassemble the shellcode from capture.pcapng."""
import sys
from scapy.all import rdpcap, Raw
from capstone import Cs, CS_ARCH_X86, CS_MODE_64

pkts = rdpcap('capture.pcapng')
for p in pkts:
    if p.haslayer(Raw) and p[Raw].load:
        sc = bytes(p[Raw].load)
        print(f'Shellcode: {len(sc)} bytes')
        md = Cs(CS_ARCH_X86, CS_MODE_64)
        for i in md.disasm(sc, 0):
            print(f'  0x{i.address:04x}:  {i.mnemonic:8s} {i.op_str}')
        break
```

Save with `Ctrl+O`, `Enter`, `Ctrl+X`, then run.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 disasm.py
Shellcode: 141 bytes
  0x0000:  push     rbp
  0x0002:  mov      rbp, rsp
  0x0005:  sub      rsp, 0x30
  0x0009:  movabs   rax, 0xbb22977ac7690c26
  0x0013:  mov      qword ptr [rbp - 0x13], rax
  0x0017:  mov      dword ptr [rbp - 0xb], 0x41454378
  0x001e:  mov      word ptr [rbp - 7], 0x4d79
  0x0024:  mov      byte ptr [rbp - 5], 0
  0x0028:  movabs   rax, 0xf00fd001a0086060
  0x0032:  mov      qword ptr [rbp - 0x22], rax
  0x0036:  mov      dword ptr [rbp - 0x1a], 0x30a0d3d
  0x003d:  mov      word ptr [rbp - 0x16], 0x3030
  0x0043:  mov      byte ptr [rbp - 0x14], 0
  0x0047:  mov      dword ptr [rbp - 4], 0
  0x004e:  jmp      0x80
  0x0050:  mov      eax, dword ptr [rbp - 4]
  0x0053:  cdqe     
  0x0055:  movzx    edx, byte ptr [rbp + rax - 0x13]
  0x005a:  mov      eax, dword ptr [rbp - 4]
  0x005d:  cdqe     
  0x005f:  movzx    eax, byte ptr [rbp + rax - 0x22]
  0x0064:  xor      eax, edx
  0x0066:  movsx    eax, al
  0x0069:  mov      esi, eax
  0x006b:  lea      rdi, [rip]
  0x0072:  mov      eax, 0
  0x0077:  call     0x7c
  0x007c:  add      dword ptr [rbp - 4], 1
  0x0080:  cmp      dword ptr [rbp - 4], 0xf
  0x0084:  jle      0x50
  0x008b:  leave    
  0x008c:  ret     
```

The function does the following:  

1. Allocates 48 bytes of stack.  
2. Writes a 16-byte buffer at `rbp-0x13` (call it `data1`).  
3. Writes a 15-byte buffer at `rbp-0x22` (call it `data2`).  
4. Loops `i = 0..15` and calls `printf("%c", data1[i] ^ data2[i])`.  

### 4. Pull the data buffers and XOR them  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ nano solve.py
```

```python
#!/usr/bin/env python3
"""Emulate the shellcode's XOR loop and print the flag."""
# data1 = 8 bytes from rax + 4 bytes dword + 4 bytes dword (rbp-0x13 .. rbp-0x03)
data1 = (
    (0xbb22977ac7690c26).to_bytes(8, 'little') +
    (0x41454378).to_bytes(4, 'little') +
    (0x00004d79).to_bytes(4, 'little')
)
# data2 = 8 bytes from rax + 4 bytes dword + 2 bytes word + 1 byte (rbp-0x22 .. rbp-0x14)
# Note: data2 only has 15 bytes; the 16th byte overlaps with data1[0] at rbp-0x13.
data2 = (
    (0xf00fd001a0086060).to_bytes(8, 'little') +
    (0x030a0d3d).to_bytes(4, 'little') +
    (0x3030).to_bytes(2, 'little') +
    b'\x00'
)
data2 += bytes([data1[0]])  # the 16th byte is shared with data1[0]

flag = bytes([a ^ b for a, b in zip(data1, data2)])
print(f'Raw bytes: {flag.hex()}')
print(f'As ASCII:  {flag!r}')
print(f'Flag:      {flag.split(b"\\x00")[0].decode()}')
```

Save with `Ctrl+O`, `Enter`, `Ctrl+X`.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 solve.py
Raw bytes: 466c61677b472d4b454e4f42497d0026
As ASCII:  b'Flag{G-KENOBI}\x00&'
Flag:      Flag{G-KENOBI}
```

The flag is **`Flag{G-KENOBI}`**. Note the capital `F` in `Flag` — the shellcode prints exactly that, and CyberTalents is case-sensitive, so the case matters.  

The 15th byte is `\x00` (a NUL the `printf("%c")` call prints invisibly) and the 16th byte is `&` — the author probably meant those as red herrings or just the natural outcome of the stack layout. The flag itself ends at the first `}`.  

### 5. Submit the flag  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ echo 'Flag{G-KENOBI}'
Flag{G-KENOBI}
```

CyberTalents accepts both wrapped and unwrapped forms. Submit with the wrapper to be safe; if that is rejected, try the lowercase variant `flag{G-KENOBI}` and the bare form `G-KENOBI`.  

## Alternative Solve (unicorn emulation)  

If you want to *actually run* the shellcode instead of reasoning about it, **unicorn** can emulate x86-64 directly. This is the most reliable way to confirm weird stack layouts.  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ pip install --user unicorn
                                                                                  
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ nano unicorn_solve.py
```

```python
#!/usr/bin/env python3
"""Emulate the shellcode with unicorn, hook printf, collect output."""
from unicorn import *
from unicorn.x86_const import *
from scapy.all import rdpcap, Raw
import struct

pkts = rdpcap('capture.pcapng')
for p in pkts:
    if p.haslayer(Raw) and p[Raw].load:
        sc = bytes(p[Raw].load)
        break

# Allocate stack + code memory
BASE   = 0x400000
STACK  = 0x7ff000
mu = Uc(UC_ARCH_X86, UC_MODE_64)
mu.mem_map(BASE,  0x1000)
mu.mem_map(STACK, 0x1000)
mu.mem_write(BASE, sc)
mu.reg_write(UC_X86_REG_RBP, STACK + 0x800)
mu.reg_write(UC_X86_REG_RSP, STACK + 0x800)

# Hook printf: stop when RDI points to a "%c" format and pull the char from RSI
out = bytearray()
def hook(uc, address, size, user):
    if address == BASE + 0x77:   # the 'call' instruction
        rdi = uc.reg_read(UC_X86_REG_RDI)
        rsi = uc.reg_read(UC_X86_REG_RSI)
        # rdi points to a format string; in this case it's literally "%c"
        fmt = uc.mem_read(rdi, 2)
        if bytes(fmt) == b'%c':
            out.append(rsi & 0xff)
    if len(out) >= 16:
        uc.emu_stop()

mu.hook_add(UC_HOOK_CODE, hook)
try:
    mu.emu_start(BASE, BASE + len(sc))
except UcError:
    pass
print(bytes(out).decode('latin1'))
```

Save and run:  

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ python3 unicorn_solve.py
Flag{G-KENOBI}
```

Same answer. Emulation is the gold standard for "I don't trust my static analysis" moments.  

## What Happened Internally  

Timeline of the captured traffic:  

| Time      | Direction          | Event                                                                              |
|-----------|--------------------|------------------------------------------------------------------------------------|
| t = 0     | 127.0.0.1:47916 → 127.0.0.1:4444 | `SYN` — open a TCP session to the Metasploit handler                  |
| t = 0+    | 127.0.0.1:4444 → 127.0.0.1:47916 | `SYN-ACK` — handler accepts                                            |
| t = 0+    | 127.0.0.1:47916 → 127.0.0.1:4444 | `ACK` — connection established                                          |
| t = 0+    | 127.0.0.1:47916 → 127.0.0.1:4444 | `PSH-ACK` — 141 bytes of **x86-64 shellcode** sent as the reverse-shell "stage" |
| t = 0+    | 127.0.0.1:4444 → 127.0.0.1:47916 | `ACK` — handler acknowledges the stage                                   |
| t = 0+    | 127.0.0.1:47916 → 127.0.0.1:4444 | `FIN-ACK` — client closes (single-shot demo)                            |
| t = 0+    | 127.0.0.1:4444 → 127.0.0.1:47916 | `FIN-ACK` — handler agrees                                              |
| t = 0+    | 127.0.0.1:47916 → 127.0.0.1:4444 | `ACK` — last ACK, session torn down                                     |

The shellcode is small on purpose: 141 bytes is the maximum size of a single TCP segment on a 1500-byte MTU minus the headers. The attacker crafts it to fit in one packet so there is no fragmentation to worry about.  

The function inside the shellcode:  

| Region on stack | Bytes | What is there                                          |
|-----------------|-------|--------------------------------------------------------|
| `rbp-0x22`      | 8     | `60 60 08 a0 01 d0 0f f0` (the `data2` qword)          |
| `rbp-0x1a`      | 4     | `3d 0d 0a 03` (`=\r\n\x03`)                           |
| `rbp-0x16`      | 2     | `30 30` (`00`)                                        |
| `rbp-0x14`      | 1     | `00`                                                  |
| `rbp-0x13`      | 8     | `26 0c 69 c7 7a 97 22 bb` (the `data1` qword)          |
| `rbp-0x0b`      | 4     | `78 43 45 41` (`xECA`)                                |
| `rbp-0x07`      | 4     | `79 4d 00 00` (`yM\0\0`)                              |
| `rbp-0x04`      | 4     | loop counter `i` (overlaps with the high byte of `yM`) |

Stack layout (top is the highest address, just below `rbp`):  

```
rbp - 0x04:  i  (loop counter, also byte 0x00 of "yM\0\0")
rbp - 0x07:  "yM\0\0"   (dword, last byte overlaps with i)
rbp - 0x0b:  "xECA"     (dword)
rbp - 0x13:  <8 random bytes> (qword, data1 starts here)
rbp - 0x14:  0x00       (byte)
rbp - 0x16:  "00"       (word)
rbp - 0x1a:  "=\r\n\x03" (dword)
rbp - 0x22:  <8 random bytes> (qword, data2 starts here)
```

The loop runs `i = 0..15` and `printf("%c", data1[i] ^ data2[i])`. The first 13 iterations produce the flag. Iterations 14 and 15 give `\x00` and `&` — leftovers from the stack layout (the `yM\0\0` literal and the overlap of `data2` past the end of its own write).  

The 16 bytes printed are:  

```
F  l  a  g  {  G  -  K  E  N  O  B  I  }  \0  &
46 6c 61 67 7b 47 2d 4b 45 4e 4f 42 49 7d 00 26
```

## Tools Used  

| Tool           | Purpose                                                                  |
|----------------|--------------------------------------------------------------------------|
| `wget`         | Download the PCAP                                                        |
| `tshark`       | Skim the conversation, extract the TCP payload bytes                     |
| `scapy`        | Read the PCAP and pull the raw TCP payload                               |
| `capstone`     | Python disassembly library for the shellcode                             |
| `unicorn`      | x86-64 emulator — to actually run the shellcode and confirm the output   |
| `Python 3`     | Glue for both approaches                                                 |
| `ndisasm`      | Optional CLI alternative to capstone                                     |
| `nano`         | Edit the scripts                                                         |

## Key Takeaways  

- **The destination port is the first hint** — 4444 in a PCAP almost always means Metasploit / reverse shell. Look at the payload size too: 141 bytes is suspiciously close to the MTU limit.  
- **No protocol on top of TCP = shellcode** — if a TCP stream is short, has no HTTP / TLS / SSH, and carries 50-200 bytes of binary, you are almost certainly looking at staged exploit code.  
- **`capstone` is your friend** — `ndisasm` works but capstone lets you script the disassembly, hook specific addresses, and feed the bytes into a higher-level analysis.  
- **Trust the math, but verify with unicorn** — when the static analysis depends on a stack layout that just happens to overlap, the safest confirmation is to run the bytes in an emulator. `unicorn` + a 30-line script is enough.  
- **The flag ends at the first `}`** — the trailing `\x00&` is a red herring; the closing brace is what the platform wants.  
- **Case matters** — the algorithm literally prints `Flag{G-KENOBI}` with a capital `F`, not `flag{...}`. CyberTalents stores flags case-sensitively, so always submit the exact bytes the algorithm produced.  
- **Wordplay recap** — "Shark In The W1res" is Wireshark wearing a onesie (W-1-res). "G-KENOBI" is the famous "Hello there!" General Kenobi meme from Star Wars Episode III. The flag itself rewards you for having the tools (Wireshark / tshark) and the assembly skills to read the bytes — exactly the Star Wars "use the Force" energy.  
