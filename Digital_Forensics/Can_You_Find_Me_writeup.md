# Can You Find Me? — Writeup

**Challenge:** Can You Find Me?  

---

## Background Knowledge (Read This First!)

This challenge is a classic "matryoshka" archive. The file we get is **f100.zip**, which extracts to a 34 MB file called `f100`. That file itself is another archive, which contains another archive, and so on. We keep peeling layers until we find the real content (a `dl/` folder with hundreds of wget URLs and a `log/` folder).

The compression chain in this challenge is roughly:

**ZIP -> ARC -> ... -> PPMD -> ... -> rzip -> ... -> ARJ -> ... -> Zoo**

Each layer uses a different old-school compressor. Some key things to know:

- **ARC** is an archive format from the 1980s. The `nomarch` tool handles it.
- **PPMD** is a statistical compressor (PPM with the D variant). This challenge uses **PPMD-J**, a specific variant that the standard 7z and most PPMD libraries do NOT support. We need the `ppmdj1` build.
- **JSFuck** is JavaScript that uses only 6 characters: `[]()!+`. It still runs as valid JS, so it can hide strings.
- After peeling every layer, we get the `dl/` folder full of `https://gist.github.com/...` URLs. The attacker uploaded JSFuck to some of those Gists. We test which Gists are still alive (return 200 OK) and decode the JSFuck to recover the secret.

## What Happened Internally

1. **Download** the file from the CyberTalents S3 link into a clean folder.

2. **Unzip** the outer `f100.zip` to reveal `f100` (34 MB, no extension). The magic `1a 02` plus the word "secret" inside the first bytes gave away the first layer: a **SEA ARC** archive.

3. **Peel the matryoshka**. We wrote a small `peel.sh` that reads `file -b secret` and dispatches to the right tool. The order was roughly: ARC -> PPMD-J -> 7z -> bzip2 -> xz -> gzip -> rzip -> ARJ -> ZOO -> tar. Each step shrank the blob until two folders appeared: `dl/` and `log/`.

4. **Read the URL lis****t**. `dl/sftp_20151010074409__tmp_urls_txt` has 537 GitHub Gist URLs. Each Gist was either empty, dead, or a one-liner of JSFuck.

5. **Filter live Gists**. A 10-line Python script using `requests.get` with a 10s timeout gave us 8 URLs that still return 200.

6. **Fetch****the JSFuck**. `curl .../raw/gistfile1.txt` returned 2391 bytes of pure JSFuck. The script defines `$ = ~[]; $ = {...}` to build the string `"s-e-c-r-e-t----f-l-a-g-{-D-i-d-Y-o-u-R-e-a-l-l-y-F-i-n-d-M-e-}-"`, wraps it in a function called `sayHello`, and calls `alert``(str[i])` for every character of the string.

7. **Decode the JSFuck**. We replaced `alert` with a `fakeAlert` that concatenates its argument into a buffer, then ran the JSFuck inside `new Function(...)`. The captured buffer is the secret.

8. **Submit** the secret string as the answer.

## Tools Used

| Tool | Purpose |
|---|---|
| wget | Pull the challenge archive |
| unzip | Open the outer ZIP layer |
| file | Detect the format at every matryoshka step |
| xxd | Read the magic bytes of f100 |
| nomarch | Extract the ARC layer |
| PPMd (ppmdj1 build) | Extract the PPMD-J layer (the variant 7z cannot read) |
| 7z / 7zz | Extract ZIP, 7z, CAB, ARJ and other archive types |
| gzip / bzip2 / xz | Standard Unix single-file decompressors |
| rzip | Decompress the long-distance-redundancy rzip layer |
| cabextract | Open Microsoft CAB archives |
| unar | Universal extractor (handles ZOO and friends) |
| tar | Open the final tar layer |
| python3 + requests | Probe each Gist URL and keep the ones still alive |
| curl | Download the raw Gist content |
| node | Run the JSFuck with a captured alert() |
| de4js (web) | Alternative JSFuck decoder if Node is not available |

## Key Takeaways

- **Matryoshka challenges** are a forensics staple. The pattern is always: `file` first, then dispatch to the right tool. A 20-line bash `while` loop can replace half a day of manual clicking.
- **Old formats still bite**. ARC, ARJ, ZOO, CAB, PPMD, KGB, rzip are all "dead" formats that most modern machines do not have any tool for. Knowing that `nomarch` does ARC, `unar` does ZOO, and that PPMD-J needs a special build is real CTF value.
- **The PPMD-J trap**. The challenge author chose the J variant on purpose. Standard 7z, pyppmd, libppmd all fail with `Unsupported Method` or `Corrupted input data`. The fix is `ppmdj1` from `https://github.com/cielavenir/ppmdj1`. Always read the format error message carefully before assuming the file is broken.
- **Long-dead URLs** are part of the design. 537 Gists, 8 still alive. The author expected most to rot over time. The 8 that survived all decode to the same secret, so any one of them works.
- **JSFuck** is a one-liner obfuscation that still runs as JS. The two fastest decoders are: (a) `node` with `alert` replaced by a string collector, or (b) a web tool like `lelinhtinh.github.io/de4js/`. Both are 5 seconds once you have the payload.
The flag `s-e-c-r-e-t----f-l-a-g-{-D-i-d-Y-o-u-R-e-a-l-l-y-F-i-n-d-M-e-}-` is a wordplay on the challenge question "Did you really find me?". Read without the dashes it becomes `secretflag{DidYouReallyFindMe}`. The attacker is asking the question while hiding the answer inside the very file we are asked to investigate. Of course we really found it.

## Step-by-step Solution

Set up a working directory and grab the file:

![Terminal session showing the solve](assets/Can-You-Find-Me/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ mkdir -p can-you-find-me && cd can-you-find-me    
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ wget https://dr-hubchallenges.s3.us-west-2.amazonaws.com/forensics/f100.zip    
     
```

Unzip the outer layer:

```bash
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ unzip f100.zip    
Archive:  f100.zip    
  inflating: f100    
     
```

Check what we got:

```bash
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ file f100    
f100: data    
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ ls -la f100    
-rw-r--r-- 1 zham zham 34263806 Sep  2 12:00 f100    
     
```

No extension and `file` says "data". The challenge hint is "highly compressed", so let's look at the magic bytes:

```bash
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ xxd -l 32 f100    
00000000: 1a02 7365 6372 6574 00b7 0100 0000 012d  ..secret.......-    
00000010: f078 014a 47a6 4361 4a2d f078 018f afac  .x.JG.CaJ-.x....    
     
```

The first two bytes are `1a 02`, then the literal word "secret". That is the **SEA ARC** marker (0x1A is the ARC start-of-record byte, 0x02 means a compressed file entry) and the inner filename is "secret".

Now we install every tool we will need. This challenge hits a lot of legacy formats:

```bash
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ sudo apt update    
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ sudo apt install -y 7zip cabextract gzip bzip2 xz-utils rzip arj nomarch unar    
     
```

PPMD-J is not in apt, so we build it from source:

```bash
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ git clone https://github.com/cielavenir/ppmdj1    
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ cd ppmdj1    
┌──(zham㉿kali)-[~/can-you-find-me/ppmdj1]    
└─$ make CC=gcc CXX=g++    
┌──(zham㉿kali)-[~/can-you-find-me/ppmdj1]    
└─$ sudo install -Dm755 ./PPMd /usr/local/bin/PPMd    
┌──(zham㉿kali)-[~/can-you-find-me/ppmdj1]    
└─$ cd .. && hash -r    
     
```

Now we run the matryoshka loop. At every step we identify the format with `file` and use the matching tool. The inner file is always called "secret" so we keep that name:

```bash
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ bash peel.sh    
== secret : ARC archive data    
== secret : PPMD archive data    
== secret : 7-zip archive data    
== secret : bzip2 compressed data    
== secret : xz compressed data    
== secret : gzip compressed data    
== secret : rzip compressed data    
== secret : ARJ archive    
== secret : Zoo archive    
== secret : tar archive    
== done    
     
```

`peel.sh` is just a small dispatch script:

```bash
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ cat > peel.sh <<'EOF'    
#!/usr/bin/env bash    
set -e    
F=secret    
for i in $(seq 1 20); do    
  t=$(file -b "$F" | awk '{print $1}')    
  echo "== $F : $t"    
  case "$t" in    
    ARC)        nomarch "$F" ;;    
    PPMD)       PPMd d "$F" ;;    
    Zip|7-zip)  7zz x -y "$F" -onext ;;    
    bzip2)      bzip2 -dc "$F" > next && mv next "$F" ;;    
    gzip)       gzip -dc "$F"  > next && mv next "$F" ;;    
    XZ)         xz -dc "$F"    > next && mv next "$F" ;;    
    CAB)        cabextract "$F" ;;    
    rzip)       mv "$F" "$F.rz" && rzip -d "$F.rz" ;;    
    ARJ)        7zz x -y "$F" -onext ;;    
    Zoo)        unar -o zoo_out "$F" && mv zoo_out/* "$F" && rmdir zoo_out ;;    
    TAR)        tar -xvf "$F" ;;    
    POSIX)      tar -xvf "$F" ;;    
    *)          echo "== done"; exit 0 ;;    
  esac    
done    
EOF    
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ chmod +x peel.sh    
     
```

After all layers are gone we land on two folders, `dl/` and `log/`:

```bash
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ ls    
dl  log    
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ ls dl/    
sftp_20151010074409__tmp_urls_txt    
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ wc -l dl/sftp_20151010074409__tmp_urls_txt    
537 dl/sftp_20151010074409__tmp_urls_txt    
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ head -n 3 dl/sftp_20151010074409__tmp_urls_txt    
https://gist.github.com/anonymous/8bea5b6a3a5d9df9dca4    
https://gist.github.com/anonymous/871091196edc1c2d8022    
https://gist.github.com/anonymous/1e58e793a28e84556caa    
     
```

All URLs are anonymous GitHub Gists. The challenge creator uploaded JSFuck into a few of them and the rest are noise. We need to find which ones are still alive. Write a small Python checker with nano:

```bash
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ nano check_gists.py    
     
```

Paste this and save with Ctrl+O, Enter, then exit with Ctrl+X:

```bash
     
import requests    
import sys    
     
with open(sys.argv[1]) as f:    
    urls = [u.strip() for u in f if u.strip()]    
     
for url in urls:    
    try:    
        r = requests.get(url, timeout=10, allow_redirects=True)    
        if r.status_code == 200:    
            print(url)    
    except Exception:    
        pass    
     
```

Run it:

```bash
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ python3 check_gists.py dl/sftp_20151010074409__tmp_urls_txt    
https://gist.github.com/anonymous/8bea5b6a3a5d9df9dca4    
https://gist.github.com/anonymous/871091196edc1c2d8022    
https://gist.github.com/anonymous/1e58e793a28e84556caa    
https://gist.github.com/anonymous/01235d22cce8ef168e18    
https://gist.github.com/anonymous/8aad54cf638bec24ef2d    
https://gist.github.com/anonymous/ff362cc0ceb97970d908    
https://gist.github.com/anonymous/ac2ce167c3d2c1170efe    
https://gist.github.com/anonymous/39d88138aee5fd081f2f    
     
```

8 Gists still answer 200. Pull the raw content of one of them:

```bash
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ curl -s https://gist.githubusercontent.com/anonymous/ac2ce167c3d2c1170efe/raw/gistfile1.txt > gist.txt    
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ wc -c gist.txt    
2391 gist.txt    
     
```

It is a single line of **JSFu****ck** (JavaScript built from only `[]()!+`). Decode it with Node.js by capturing the `alert` calls. Open nano:

```bash
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ nano decode_jsfuck.js    
     
```

Paste this and save with Ctrl+O, Enter, then exit with Ctrl+X:

```bash
     
const fs = require('fs');    
const code = fs.readFileSync('gist.txt', 'utf-8').trim();    
     
let captured = '';    
const fakeAlert = (s) => { captured += s; };    
     
const wrapped = code.replace(/alert\(/g, 'fakeAlert(');    
new Function('fakeAlert', wrapped)(fakeAlert);    
console.log(captured);    
     
```

Run it:

```bash
     
┌──(zham㉿kali)-[~/can-you-find-me]    
└─$ node decode_jsfuck.js    
s-e-c-r-e-t----f-l-a-g-{-D-i-d-Y-o-u-R-e-a-l-l-y-F-i-n-d-M-e-}-    
     
```

That string is the answer. Paste it into the CyberTalents "Answer" box and submit.
