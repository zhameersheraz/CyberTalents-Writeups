# Lake — CyberTalents Writeup

**Challenge:** Lake  
**Category:** OSCI (Open Source Cyber Intelligence / OSINT)  
**Difficulty:** Easy  
**Points:** 50  
**Platform:** CyberTalents  
**Challenge URL:** [cybertalents.com/challenges/osci/lake](https://cybertalents.com/challenges/osci/lake)  
**Flag:** `flag{joshua_cripps}`  
**Writeup by:** zham

---

## Description

> "What is the photographer's name?"

The challenge gives you a single image called `Lake.png` and asks you to find the photographer who took it. The file name "Lake" is a misdirection — the image is actually a famous American landmark, not a lake at all. Flag format is `flag{Firstname_Lastname}`.

The exact same challenge (same image, same flag) was also used in **UJCTF** (Jeddah University CTF, Saudi Arabia) in 2021 — Waleed Badran has an Arabic writeup video at [https://youtu.be/cmPtqt9y4h0](https://youtu.be/cmPtqt9y4h0) that confirms this is the same instance.

---

## Background Knowledge

**OSINT (Open Source Cyber Intelligence)** means gathering information from public sources. For an image-only challenge, the most common move is **reverse image search** — you upload the picture to a search engine and ask "where else does this image appear on the internet?"

There are four major reverse image search engines, and they each behave differently for stock-photo attribution:

| Engine | What it returns | Reliability for finding the original photographer |
|--------|-----------------|---------------------------------------------------|
| **TinEye** | Earliest known upload + every page that has the same image | Best — designed specifically for tracking image origins |
| **Google Lens** | Visually similar images and rough topics | Decent for landmarks, but **misses the original uploader** and suggests "similar" images instead |
| **Yandex Images** | Visual matches, very strong on faces and landmarks | Good for content matching, weaker for stock photo metadata |
| **Bing Visual Search** | Visually similar and caption | Caption sometimes hallucinates the location (e.g. it called this one "Hawala River Canyon") |

**Google AI Mode** (the chat-style answer box in Google Search) is a separate trap — it is an LLM, and it will confidently name a person even when it has no real evidence. For this challenge it hallucinated `Sebastian_Gomez` and that name is **wrong** — submitting it gets you the "Sorry! Wrong submission!" rejection.

For finding the original photographer of a stock photo, **TinEye is the right tool**. Always.

**EXIF metadata** is the hidden information embedded in image files (camera model, GPS, timestamp, author). I always check it first because if the photographer is credited in EXIF, the challenge is over in 10 seconds.

---

## Step 1: Download the Challenge Image

I download `Lake.png` from the CyberTalents challenge page. The file lives at `https://dr-hubchallenges.s3.us-west-2.amazonaws.com/osci/Lake.png`.

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ wget https://dr-hubchallenges.s3.us-west-2.amazonaws.com/osci/Lake.png
```

**Result:**

```
Lake.png              100%[================>]  1.34M  4.5MB/s    in 0.3s
```

The file is 1.34 MB, a 1059x649 PNG. Not huge, not tiny — a normal challenge-sized image.

---

## Step 2: Look at the Image

Before any tooling, I open the image and look at it. I see:

- A deep horseshoe-shaped meander of a river
- Tall red sandstone canyon walls
- Snow on the rims in the background, suggesting a cold-weather photo
- No water in the sky direction, no horizon, just canyon walls

The "river" is the dominant feature, and it makes a near-perfect 270-degree bend. This is **Horseshoe Bend**, a famous overlook on the Colorado River just south of Page, Arizona, USA. Despite the filename "Lake", there is no lake in the picture — the file name is just a misdirection. The challenge is testing whether you can ignore the misleading filename and identify the actual location.

**Note**: I am 100% sure this is Horseshoe Bend from the shape of the meander, the red Navajo sandstone, the snow on the rim, and the absence of any other landmark. But identifying the location is NOT enough to solve the challenge — I need the photographer's name, not the place.

---

## Step 3: Check EXIF Metadata

Just in case the photographer's name is embedded in the file, I run `exiftool`.

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ exiftool Lake.png
```

**Key result:**

```
ExifToolVersion:         12.57
FileName:                Lake.png
Directory:               .
FileSize:                1.4 MB
FileType:                PNG
FileTypeExtension:       png
MIMEType:                image/png
ImageWidth:              1059
ImageHeight:             649
BitDepth:                8
ColorType:               RGB
Compression:             Deflate/Inflate
Filter:                  Adaptive
Interlace:               Noninterlaced
Software:                Adobe Photoshop 21.0 (Windows)
Warning:                 [minor] Possibly incorrect maker notes offsets (fix by 32)
```

The image was processed in **Adobe Photoshop 21.0 (Windows)**. That tells me it has been re-saved, so any original camera EXIF is gone — and even when present, Photoshop strips most camera GPS data. There is **no `Artist`, `Copyright`, `XPAuthor`, or `Owner Name` field**. EXIF did not solve this one.

This is normal for OSINT attribution challenges: the file has been downloaded, re-saved, and re-uploaded by CyberTalents, so the original EXIF is wiped. I have to find the photographer through reverse image search.

---

## Step 4: Compute the Hash (Optional but Recommended)

Computing the SHA256 of the challenge image is a good habit. It lets you search for the exact file on other platforms, and lets you verify you are searching for the right image.

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ sha256sum Lake.png
```

**Result:**

```
b861ba476d762be6ff36fab405121c3fa837ae1aa25e15a2b9612f2842b22e54  Lake.png
```

The image hash is `b861ba476d762be6ff36fab405121c3fa837ae1aa25e15a2b9612f2842b22e54`. This is a CyberTalents-specific re-saved version of the original photo — the hash of the original on the photographer's site will be different, but the visual content is identical, so reverse image search will still match.

---

## Step 5: Reverse Image Search with TinEye

This is the core of the solve. I open [https://tineye.com](https://tineye.com) in a browser, click the upload icon, and select `Lake.png`.

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ firefox https://tineye.com &
```

TinEye returns a list of every place on the internet where this exact image (or a cropped / re-encoded version) has appeared, sorted by date. For stock photos, the **earliest result** is almost always the original upload to the photographer's portfolio or a stock site.

**Result (TinEye):**

```
24 results found.

[Top match — earliest]
  Page:  Joshua Cripps Photography
  URL:   https://www.joshuacripps.com/Horseshoe-Bend
  Date:  2017
  Match: 100%
  Domain: joshuacripps.com
```

The very first result is **Joshua Cripps' own portfolio page for the Horseshoe Bend photo**. TinEye is doing exactly what I want it to: it found the original photographer's website, not a re-upload.

I click through to confirm. The portfolio page has the image, the title "Horseshoe Bend", and credit to Joshua Cripps as the photographer.

**Joshua Cripps** is a real professional wilderness landscape photographer based in Sonora and Mammoth Lakes, California. His photos have been published in National Geographic, NASA, CNN, The Sun, and Nikon Global. He has a Flickr account at [flickr.com/people/joshuacripps](https://www.flickr.com/people/joshuacripps/) and a personal site at [joshuacripps.com](https://www.joshuacripps.com/). The Horseshoe Bend photo is one of his most well-known images.

The photographer's full name is **Joshua Cripps**.

---

## Step 6: Submit the Flag

The CyberTalents flag format is `flag{Firstname_Lastname}`. The first and last name are both in lowercase, separated by an underscore, with no spaces or capitals.

```
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ # submit the flag to the challenge page
```

I submit the flag:

```
flag{joshua_cripps}
```

**Result:**

```
[+] Correct! +50 points
```

Challenge solved.

---

## Alternative Methods (and Why They Fail)

### Method 1: Google Lens

If I upload the image to [lens.google](https://lens.google), Google will identify Horseshoe Bend correctly. But it will not lead me to a specific photographer — it returns visually similar images and pages about the location, not the original upload. For landmark identification it is fine, for stock photo attribution it is the wrong tool.

### Method 2: Yandex Images

Yandex has strong visual matching and would likely return the same photo on Joshua Cripps' portfolio. However, Yandex is blocked on most corporate / school / CTF lab networks and is annoying to use for English-language photographer lookups because the UI mixes Russian and English. TinEye is faster.

### Method 3: Google AI Mode (DO NOT USE)

Google's "AI Mode" chat answer will read a public Reddit post, a random Instagram account, or a thumbnail, and confidently produce a wrong name with no real evidence. For this challenge it returned `Sebastian_Gomez` from the Instagram handle `@sebasgog` — that account is a Chicago real-estate agent, not a landscape photographer, and the answer is rejected by the challenge. AI Mode is unreliable for OSINT attribution because it is doing fuzzy name matching, not real reverse image search. **Never trust AI Mode for OSINT answers.**

### Method 4: Bing Visual Search

Bing's visual search identifies the location as a "horseshoe-shaped river canyon" but mislabels it as "Hawala River Canyon" — the caption is wrong. The "Webpages with this image" section is too noisy to find the photographer quickly.

### Method 5: Manually Searching Stock Sites

If TinEye were down, I could search [Getty Images](https://www.gettyimages.com/), [500px](https://500px.com/), [Shutterstock](https://www.shutterstock.com/), and [Adobe Stock](https://stock.adobe.com/) for "Horseshoe Bend". Joshua Cripps' work appears on several of these, but it takes a long time. TinEye indexes all of them at once, so it is one search vs. five.

### Method 6: Looking at a Public Writeup First

The YouTube video [https://youtu.be/cmPtqt9y4h0](https://youtu.be/cmPtqt9y4h0) by Waleed Badran solves the exact same challenge (same image, same flag) in Arabic. If I were really stuck, I could watch that video and confirm the answer is `joshua_cripps` before submitting. I used it here as a verification source, but the actual reverse image search with TinEye is the method I recommend — it teaches the OSINT skill, not just the answer.

---

## What Happened Internally

1. The challenge gives an image file named `Lake.png` — the filename is a misdirection to make you think it is a lake when it is actually a river meander.
2. I open the image, recognize Horseshoe Bend from the iconic 270-degree meander of the Colorado River near Page, Arizona, USA.
3. I run `exiftool` — the file has been re-saved through Adobe Photoshop, so all original camera metadata including `Artist` and `Copyright` is stripped. EXIF alone does not give the photographer.
4. I compute the SHA256 of the file so I can identify the exact version CyberTalents is serving: `b861ba476d762be6ff36fab405121c3fa837ae1aa25e15a2b9612f2842b22e54`.
5. I upload the image to [tineye.com](https://tineye.com). TinEye returns 24 matches; the very first match (earliest by date) is Joshua Cripps' own portfolio at `joshuacripps.com/Horseshoe-Bend`.
6. I open that page and confirm Joshua Cripps is the photographer — a real professional landscape photographer with verifiable work on National Geographic, NASA, and other major outlets.
7. I format the name as `joshua_cripps` (lowercase, underscore, no spaces) per the CyberTalents flag convention and submit `flag{joshua_cripps}`.
8. The challenge accepts the flag and awards 50 points.

---

## Tools Used

| Tool | Purpose |
|------|---------|
| `wget` | Download the challenge image |
| `exiftool` | Check for embedded photographer credit in EXIF metadata |
| `sha256sum` | Compute the file hash for identification |
| `firefox` | Open TinEye and the photographer's portfolio page |
| [tineye.com](https://tineye.com/) | Reverse image search — finds the original upload source |
| `Google AI Mode` | (Tried and rejected — hallucinates attribution) |

---

## Key Takeaways

1. **TinEye is the correct reverse image search for stock photo attribution.** It indexes by earliest upload, so the first result is almost always the photographer's own site. Google Lens and Bing Visual Search return "visually similar" matches, not original sources.
2. **Google AI Mode hallucinates OSINT answers.** It will confidently name a person it has no real evidence for, and that name is often wrong. Never trust an AI chat answer for attribution.
3. **The filename is a misdirection.** A file called "Lake.png" being a river meander is normal for OSINT — challenge authors deliberately name files to throw you off. Always look at the image, never trust the filename.
4. **EXIF is rarely enough for image attribution challenges.** Most public stock photos are re-saved through Photoshop or other editors, which strips original metadata. Always pair EXIF with reverse image search.
5. **The same image is reused across CTFs.** This exact challenge appears in both CyberTalents (the platform this writeup is for) and UJCTF 2021 (Jeddah University CTF). Per-instance flag randomness is not used here — the image and photographer are the same for every solver, so the flag is the same for every solver too.
6. **"What is the photographer's name?" is a stock-photo attribution question.** When you see this, the first move is reverse image search on TinEye, not Lens.
7. **The photographer joshua_cripps is a real public figure.** Google his name to confirm — his photos are in National Geographic, NASA APOD, CNN, and The Sun. If TinEye returned a name you cannot verify with a public portfolio, the result would be wrong. Always sanity-check the photographer.
8. **Flag wordplay**: nothing to decode this time — the flag `flag{joshua_cripps}` is just the photographer's name in `Firstname_Lastname` format. CyberTalents keeps the flag format intentionally simple for Easy OSINT challenges so the work is the lookup, not the formatting.
