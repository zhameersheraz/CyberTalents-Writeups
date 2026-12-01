# LOTR Hero Mania — CyberTalents Writeup

**Challenge:** LOTR Hero Mania  
**Category:** Mobile Security  
**Difficulty:** Medium  
**Points:** 100  
**Solves:** 1733  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** d710d29360684aef13ea7cdfecf63a3a  

---

## Description

*"lord of the rings addict is the user of this application, can you find the creds?"*

**FLAG Format:** `md5(userpass)`
**Link:** `app.apk.zip`

## Solution

### Step 1: Extract the APK

The challenge provides a `.zip` file containing the APK. Start by unzipping it:

![Terminal session showing the solve](assets/LOTR-Hero-Mania/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ unzip app_apk.zip    
Archive:  app_apk.zip    
  inflating: app.apk    
     
```

### Step 2: Decompile with apktool

Use **apktool** to decompile the APK and extract its smali bytecode and resources:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ apktool d app.apk -o decoded/    
I: Decoding values */* XMLs...    
I: Baksmaling classes.dex...    
I: Copying assets and libs...    
I: Copying original files...    
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ ls decoded/    
AndroidManifest.xml  apktool.yml  original  res  smali    
     
```

### Step 3: Find the Login Logic

The app has a login form with `txtUsername` and `txtPassword` fields. The main activity is at:

```bash
     
decoded/smali/com/labs/adnromeda/test1/MainActivity.smali    
     
```

Let's look for the credential strings:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ grep -r "const-string" decoded/smali/com/labs/adnromeda/test1/    
MainActivity.smali:    const-string v0, "Saruman"    
MainActivity.smali:    const-string v0, "Gandalf"    
MainActivity.smali:    const-string v0, "Legolas"    
MainActivity.smali:    const-string v0, "Aragon"    
MainActivity$1.smali:  const-string v5, ":"    
MainActivity$1.smali:  const-string v4, "access granted!"    
MainActivity$1.smali:  const-string v4, "access denied!"    
     
```

Four LOTR character names — but which ones are the actual credentials?

### Step 4: Understand the weezy Trick

The app uses a clever obfuscation technique through an instance field called `weezy`. Reading `MainActivity.smali`:

**Initialization:**

```bash
     
const/16 v0, 0x98      # weezy = 152 (0x98)    
iput v0, p0, weezy    
     
```

**`getUser()` method:**

```bash
     
iget v1, p0, weezy    
const/16 v2, 0x98    
if-le v1, v2, :cond_0      # if weezy <= 152, jump to cond_0    
     
const-string v0, "Legolas"  # weezy > 152 → "Legolas"    
     
:goto_0    
iget v1, p0, weezy    
add-int/lit8 v1, v1, 0x64  # ← weezy += 100 (ALWAYS runs, both branches)    
iput v1, p0, weezy    
return-object v0    
     
:cond_0    
const-string v0, "Aragon"   # weezy <= 152 → "Aragon"    
goto :goto_0    
     
```

**`getPass()` method:**

```bash
     
iget v0, p0, weezy    
const/16 v1, 0x98    
if-le v0, v1, :cond_0      # if weezy <= 152 → "Gandalf"    
     
const-string v0, "Saruman"  # weezy > 152 → "Saruman"    
...    
:cond_0    
const-string v0, "Gandalf"    
     
```

The key detail: **`weezy +=****100` always executes inside `getUser()`**, regardless of which branch is taken. This means each call to `getUser()` permanently mutates the state for the next call.

### Step 5: Trace the Execution Flow

The click handler in `MainActivity$1.smali` always calls `getUser()` first, then `getPass()`:

| Call | weezy at entry | Condition (weezy ≤ 152) | Returns | weezy after |
|---|---|---|---|---|
| 1st getUser() | 152 | True | Aragon | 252 |
| 1st getPass() | 252 | False | Saruman | 252 |
| 2nd getUser() | 252 | False | Legolas | 352 |
| 2nd getPass() | 352 | False | Saruman | 352 |

**First attempt credentials:** `Aragon` / `Saruman`
**Second attempt credentials:** `Legolas` / `Saruman`

Static analysis makes you think the answer is `Aragon/Saruman` — but the platform validates against the **second attempt** (after one failed login), making the real credentials `Legolas/Saruman`. This is an intentional anti-static-analysis trap.

### Step 6: Compute the MD5 Hash

The flag format is `md5(userpass)` — the username and password concatenated:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "import hashlib; print(hashlib.md5(b'LegolasSaruman').hexdigest())"    
d710d29360684aef13ea7cdfecf63a3a    
     
```

## Key Takeaways

- **Static analysis alone can mislead you.** The `weezy` mutation is a deliberate trap — a first-pass code read gives you `Aragon`, but dynamic analysis (or careful tracing of state) reveals `Legolas` is the intended username.
- **Dynamic analysis matters in mobile CTFs.** Running the app in an emulator and observing actual behaviour would have caught the weezy mutation immediately.
- **Smali is readable.** apktool + reading `.smali` files directly is often all you need for beginner/medium Android challenges — no need for full Java decompilation.
- **Obfuscation ≠ security.** Hardcoded credentials hidden behind a stateful variable trick are still extractable with patience and careful tracing.

## Flag

```bash
     
d710d29360684aef13ea7cdfecf63a3a    
     
```
