# This is Sparta — CyberTalents Writeup

**Challenge:** This is Sparta  
**Category:** Web Security  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 12297  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** {J4V4_Scr1Pt_1S_Aw3s0me}  

---

## Description

*"Morning has broken today they're fighting in the shade when arrows blocked the sun they fell tonight they dine in hell"*

**FLAG Format:** `{flagbody}`
**Hint:** Easier than Ableton

## Solution

### Step 1: Open the Challenge

Clicking the challenge link opens a simple web page with a login form asking for a **Username** and **Password**. There's also a **Hint** button that says *"Easier than Ableton"* — meaning no complicated tools needed, just look at what's already on the page.

### Step 2: View the Page Source

I right-clicked the page and selected **View Page Source**. Scrolling through the HTML, I spotted a suspicious JavaScript block full of `\x` characters:

```bash
     
var _0xae5b=["\x76\x61\x6C\x75\x65","\x75\x73\x65\x72","\x67\x65\x74\x45\x6C\x65\x6D\x65\x6E\x74\x42\x79\x49\x64",    
"\x70\x61\x73\x73","\x43\x79\x62\x65\x72\x2d\x54\x61\x6c\x65\x6e\x74",...];    
     
```

This is **hex encoding** — a basic obfuscation trick. Each `\xNN` is just a character written in hexadecimal. It looks scary but it's very easy to decode.

## Key Takeaways

This challenge shows the danger of **client-side authentication**. The credentials were hidden using hex encoding — but obfuscation is not real security. Any of the three methods above can decode it in seconds. Never store credentials or sensitive logic in JavaScript that runs in the browser.

## Decoding the Hex — 3 Ways

### Method 1: Browser Console (Easiest)

Since this is JavaScript hex, the browser already understands it natively.

1. Press **F12** to open DevTools

2. Go to the **Console** tab

3. Paste any of the encoded strings and hit Enter:

```bash
     
"\x43\x79\x62\x65\x72\x2d\x54\x61\x6c\x65\x6e\x74"    
     
```

The console instantly outputs:

```bash
     
Cyber-Talent    
     
```

No tools needed — the browser does it for you.

### Method 2: CyberChef

1. Go to https://gchq.github.io/CyberChef/

2. In the **Input** box, paste the encoded string (without the quotes):

```bash
     
\x43\x79\x62\x65\x72\x2d\x54\x61\x6c\x65\x6e\x74    
     
```

3. Search for the recipe **"Unescape string"** and apply it

4. Output shows: `Cyber-Talent`

### Method 3: Kali Linux Terminal

Using `printf` — it natively interprets `\x` hex sequences:

![Terminal session showing the solve](assets/This-is-Sparta/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ printf "\x43\x79\x62\x65\x72\x2d\x54\x61\x6c\x65\x6e\x74"    
Cyber-Talent    
     
```

Or using Python:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 -c "print('\x43\x79\x62\x65\x72\x2d\x54\x61\x6c\x65\x6e\x74')"    
Cyber-Talent    
     
```

### Step 3: Read the Decoded Logic

After decoding all the hex strings, the login check function becomes clear:

```bash
     
function check() {    
    var user = document.getElementById("user").value;    
    var pass = document.getElementById("pass").value;    
     
    if (user == "Cyber-Talent" && pass == "Cyber-Talent") {    
        alert("Congratz");    
    } else {    
        alert("wrong Password");    
    }    
}    
     
```

The credentials are hardcoded:

- **Username:** `Cyber-Talent`
- **Password:** `Cyber-Talent`
### Step 4: Login and Get the Flag

I entered `Cyber-Talent` for both fields and hit **Submit**. A popup appeared:

```bash
     
Congratz    
FLAG: {J4V4_Scr1Pt_1S_Aw3s0me}    
     
```
