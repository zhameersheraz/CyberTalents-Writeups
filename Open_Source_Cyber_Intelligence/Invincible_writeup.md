# Invincible — CyberTalents Writeup

**Challenge:** Invincible  
**Category:** Open Source Cyber Intelligence (OSINT)  
**Difficulty:** Medium  
**Points:** 100  
**Flag:** FLAG{4rch1v3_Usu4LLy_C0nt41n_Us3fuL_1nf0rm4t10n}  
**Platform:** CyberTalents  
**Writeup by:** zham  

---

## Background Knowledge (Read This First!)

OSINT (Open Source Cyber Intelligence) is the practice of collecting information from publicly available sources. In username-tracking challenges, the username is the seed: once you have it, you fan out across social platforms to find where that person left breadcrumbs. The twist in this challenge is that the obvious account (Telegram) is a decoy, and the real flag was on Disqus but has since been wiped from the live page. That's where the Wayback Machine comes in: it stores snapshots of pages even after the live page changes.

For a username investigation you usually run:

- `sherlock` or `maigr``et` — sweeps hundreds of platforms for a given username
- Namechk / instantusername / osintframework.com — quick manual checkers
- Wayback Machine (web.archive.org) — recovers deleted or changed content from any URL
One critical thing to know about modern web apps: most social profile pages (Disqus, Twitter, Facebook, etc.) are JavaScript single-page apps. The bio/profile text is loaded by a JS API call after the page loads. That means `curl` on a Wayback snapshot will only give you the empty HTML shell — you have to view the page in a real browser to see the bio. The CDX API still works to find snapshot timestamps.

## What Happened Internally

A timeline of what I did and why:

1. Ran `sherlock soremanzo --print-found` — got four hits (Disqus, TikTok, Telegram, BabyRu).

2. Went for Telegram first because the `og:description` meta tag exposed a flag-shaped string `flag{i24A45Mb5I12t5c0H}`. Submitted it. Rejected. Telegram was a decoy, the value is just a username or channel ID with the right shape, not a real flag.

3. Switched to Disqus. The live profile showed an empty bio — flag had been deleted by the challenge author.

4. First attempt: tried `curl` on the Wayback snapshot to grep the bio. Returned nothing. That is because Disqus is a JS app and the bio is rendered client-side. The raw HTML in the archive has only the script tag, no bio text.

5. Queried the CDX API for snapshot timestamps. Earliest capture was 2021-03-05, which is when the bio was last updated.

6. Opened the 2021-03-05 snapshot in a real browser. Bio contained the real flag: `FLAG{4rch1v3_Usu4LLy_C0nt41n_Us3fuL_1nf0rm4t10n}`. Submitted, accepted.

The lesson: when `og:description` or any pre-rendered meta tag on a public social profile looks like a flag, treat it as untrusted. Real OSINT flags on CyberTalents tend to be intentionally placed in less obvious surfaces (bio fields, comment text, archived pages) precisely to punish the meta-tag-grebbing approach.

A second lesson: `curl` does not work on JavaScript-rendered social profile pages. The CDX API gives you the snapshot list, but to read the content you have to either (a) open the page in a browser, (b) call the underlying API directly with a session, or (c) use Wayback's `im_` (image) modifier. For this challenge, opening in a browser is the fastest path.

## Tools Used

| Tool | Version | Purpose |
|---|---|---|
| sherlock | 0.16+ | Username sweep across social platforms |
| curl | 7.x | Pull live pages and Wayback CDX API |
| Wayback Machine (web.archive.org) | — | Recover deleted Disqus bio content via archived snapshots |
| Wayback CDX API | — | List all snapshot timestamps for a URL (works in curl) |
| Firefox / Chrome | any | Render the Disqus JS page from a Wayback snapshot |
| Wayback im_ modifier | — | Render the JS page server-side as a PNG image (no browser) |
| maigret | 0.6+ (alt) | Broader alternative to sherlock with ranked results |

## Key Takeaways

- `sherlock` is the right first move for any username challenge; `--print-found` keeps the output clean.
- `og:description` and other meta tags are *not* authoritative — they are a classic decoy surface on social profile preview pages.
- When the live page is empty, the Wayback Machine CDX API (`https://web.archive.org/cdx/search/cdx?url=...`) reliably lists snapshot timestamps even when curl cannot see the content.
- Modern social profile pages are JavaScript SPAs. The raw HTML in an archive is just a script tag — the bio never lands in the page source. You must open the snapshot in a browser, or use Wayback's `im_` modifier to get a server-rendered image.
- The Wayback snapshot from 2021-03-05 is the right one because the bio says "Joined Mar 5, 2021" — that date matches the snapshot capture date, confirming it's the genuine first-time state.
- Username-tracking challenges almost always layer one decoy + one real source. The pattern: run the username sweep, ignore the platform that screams "flag" first, dig into the platform that has the lowest follower count or the most dead-looking profile.
- The flag `4rch1v3_Usu4LLy_C0nt41n_Us3fuL_1nf0rm4t10n` reads as "archive usually contain useful information" — the entire solve is a love letter to the Wayback Machine. Decode that and you remember the technique forever.
- Flag wrapper is **uppercase** `FLAG{...}` — the author used that exact case in the bio. Submitting `flag{...}` (lowercase) will be rejected.

## Step-by-step

### 1. Sweep the username

Install `sherlock` (or `maigret`) and run it against the username:

![Terminal session showing the solve](assets/Invincible/session.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ sudo apt install sherlock    
     
┌──(zham㉿kali)-[~]    
└─$ sherlock soremanzo --print-found    
[*] Checking username soremanzo on:    
     
[+] Disqus: https://disqus.com/soremanzo    
[+] TikTok: https://www.tiktok.com/@soremanzo    
[+] Telegram: https://t.me/soremanzo    
[+] BabyRu: https://www.baby.ru/u/soremanzo    
     
```

Telegram, TikTok, and BabyRu are all noise. Disqus is the one that matters.

### 2. Decoy check: the Telegram channel

If you naively grab the Telegram channel description, you'll pull a flag-looking string out of the channel's `og:description` meta tag and submit it. It will be rejected:

![The flag in the terminal output](assets/Invincible/flag.png)

```bash
     
┌──(zham㉿kali)-[~]    
└─$ curl -s https://t.me/soremanzo | grep -oE 'og:description"[^>]+'    
og:description" content="flag{i24A45Mb5I12t5c0H}">    
     
```

The `og:description` looks like a flag but is just a username slug. Submitting it gives "Sorry! Wrong submission!". The Telegram channel is a decoy, skip it.

### 3. Find Wayback snapshots of the Disqus profile (CDX API works)

The live Disqus profile shows the bio field is currently empty — the challenge author removed the flag from the live page. Use the Wayback Machine's CDX API to find archived snapshots:

```bash
     
┌──(zham㉿kali)-[~]    
└─$ curl -s "https://web.archive.org/cdx/search/cdx?url=disqus.com/by/soremanzo/&output=json&limit=20&filter=statuscode:200"    
[["urlkey","timestamp","original","mimetype","statuscode","digest","length"],    
["com,disqus)/by/soremanzo","20210305014655","https://disqus.com/by/soremanzo/","text/html","200","GKWAG22XGECKENKGZ7AOHJ3QPI727E4W","1492"],    
["com,disqus)/by/soremanzo","20210307090351","https://disqus.com/by/soremanzo/","text/html","200","PMXFQVCSVIBKBKS5SLCTMB537UV2ZBE5","1763"],    
["com,disqus)/by/soremanzo","20210714132652","https://disqus.com/by/soremanzo/","text/html","200","GKWAG22XGECKENKGZ7AOHJ3QPI727E4W","1490"],    
...    
     
```

The earliest snapshot is from **March 5, 2021** — that matches the "Joined Mar 5, 2021" date you can see in the bio of the cached page.

### 4. View the snapshot in a real browser (NOT curl)

**Important:** Disqus is a JavaScript single-page app. The bio text is rendered by the browser after the page loads. `curl` on the snapshot will only show you an empty HTML shell with a `<script src=".../initial``izer.js">` tag. You have to open the snapshot in a real browser:

- Open Firefox / Chrome
- Go to `https://web.archive.org/web/20210305014655/https://disqus.com/by/soremanzo/`
- The page loads, the bio renders
- Read the bio
The bio reads:

Oh how you find me, Never mind i knew that you will find me any way so i deleted your flag :D
FLAG{4rch1v3_Usu4LLy_C0nt41n_Us3fuL_1nf0rm4t10n}

The "i deleted your flag :D" line is the author's taunt. They mean they deleted the live page, not the archive.

### 5. Submit the flag

```bash
     
┌──(zham㉿kali)-[~]    
└─$ # paste into the CyberTalents answer box:    
FLAG{4rch1v3_Usu4LLy_C0nt41n_Us3fuL_1nf0rm4t10n}    
     
```

**Accepted.** The flag wrapper is uppercase `FLAG{...}` — that is the actual case the author used in the bio, not a writeup transcription error. Don't lowercase it; CyberTalents will reject `flag{...}`.

## Alternative Solve Methods

**Method 1 — Manual Namechk via OSINT framework (no install).** Open https://osintframework.com in a browser, click "Username / Email" → "Name Checkup" or "WhatsMyName". Enter `soremanzo`, get the same list of platforms. Then walk each profile manually. Same result, no `sherlock` install.

**Method 2 —**`maigret`**instead of**`sherlock`**.** `maigret` is the more modern fork with broader platform coverage and per-site ranking. Same one-liner:

```bash
     
┌──(zham㉿kali)-[~]    
└─$ maigret soremanzo    
     
```

Reports ~400+ accounts vs sherlock's ~250. Disqus is still the only one with a meaningful bio.

**Method 3 — Wayback's screenshot service.** Instead of opening the page in a browser, ask Wayback to render the page for you. The screenshot endpoint turns the JS page into a static image:

```bash
     
┌──(zham㉿kali)-[~]    
└─$ curl -L -o invincible_bio.png \    
  "https://web.archive.org/web/20210305014655im_/https://disqus.com/by/soremanzo/"    
     
```

The `im_` flag asks for the image-rendered version. Then read the bio from the image. Useful if you can't open a browser.

**Me****thod 4 — Skip Disqus, look at the comments instead.** Disqus users can comment on any site. Search `site:disqus.com soremanzo` in Google to find other sites where the account posted. Sometimes the flag lives in a comment, not the profile bio. Wayback Machine still applies.
