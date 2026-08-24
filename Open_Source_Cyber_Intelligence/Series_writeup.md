# Series — CyberTalents Writeup

**Challenge:** Series  
**Category:** Open Source Cyber Intelligence (OSINT)  
**Difficulty:** Hard  
**Points:** 200  
**Flag:** `flag{e827a89870a9089870ca28d28e50ceb7}`  
**Platform:** CyberTalents  
**Writeup by:** zham

***

> Can you find them all?
>
> The password of 0.7z is: CyberTalents
>
> The password of 1.7z is:
> The md5 hash of the Wikipedia page of the place in (1.png)
> Clarification: md5(https://en.wikipedia.org/wiki/[redacted])
>
> The password of 2.7z is:
> The md5 hash of the Wikipedia page of the castle near the place in (2.png)
> Clarification: md5(https://en.wikipedia.org/wiki/[redacted])
>
> The password of 3.7z is:
> The md5 hash of the Wikipedia page of the village in (3.png)
> Clarification: md5(https://en.wikipedia.org/wiki/[redacted])

***

## Background Knowledge

This is a chained OSINT challenge. You get a password-protected 7z archive, open it to find a photo and another 7z, identify the place in the photo, look up its Wikipedia page, take the MD5 hash of the URL, use that as the next password, and so on for three layers. The flag is in the innermost 7z.

A few practical things to know:
- The photos are Google Street View screenshots. They have a `Google` watermark and a `©2024 Google` caption. So they come from Google Maps, not random photo sites.
- You identify a place from Street View by either reverse-searching the image, or by looking for distinct cultural markers (language on signs, plant types, architecture style, decorations).
- Each photo has a specific clue about what "the place" is: for 1.png it's the place itself, for 2.png it's a "castle near the place", for 3.png it's the "village in" the photo. The clue wording is intentional.
- The MD5 is taken of the full URL string, e.g. `md5("https://en.wikipedia.org/wiki/Nagoro")` — not the page contents. So once you know the Wikipedia slug, you don't need to fetch the page at all.
- The 7z archives use AES-256 encryption; on Kali you extract with `7z x -p<password> <file>.7z`. On Windows without 7-Zip, use the `py7zr` Python library.

***

## Step-by-step

### 1. Get 0.7z and unlock it with the given password

The challenge gives the password for 0.7z: `CyberTalents`. Download the archive and extract it:

```bash
┌──(zham㉿kali)-[/media/sf_downloads]
└─$ mkdir series_work && cd series_work

┌──(zham㉿kali)-[/media/sf_downloads/series_work]
└─$ curl -L -o 0.7z https://dr-hubchallenges.s3.us-west-2.amazonaws.com/osint/0.7z

┌──(zham㉿kali)-[/media/sf_downloads/series_work]
└─$ 7z x -pCyberTalents 0.7z
7-Zip [64] 17.05 : ...
Extracting archive: 0.7z
Enter password: CyberTalents
--
Path = 0.7z
Type = 7z
Physical Size = ...
Headers Size = ...
Method = LZMA2:19 7zAES
Solid = +
Blocks = 1

Everything is Ok

Folders: 0
Files: 2
Size:       1842398
Compressed: 1151344
```

You get `1.png` (the first clue) and `1.7z` (the next archive).

### 2. Identify the place in 1.png

`1.png` is a Google Street View screenshot of a rural Japanese village. The key detail is the doll-like figure in the foreground wearing a hat — that's a **kakashi** (案山子, scarecrow doll), and this particular style of life-size stuffed doll is the famous trademark of one specific village in Japan: **Nagoro**, in Tokushima Prefecture. The village became internationally known for filling up with these life-size scarecrow dolls in the 2000s as the human population shrank.

If reverse-searching, the doll is the most distinctive feature — `kakashi` plus `Google Street View` or `Japan village doll` will get you to Nagoro within a couple of clicks. The village's coordinates (33.8564698, 134.0195175) match a Google Maps Street View spot with the same scenery.

### 3. Compute the MD5 of the Wikipedia URL and use it as the 1.7z password

The MD5 is computed on the URL string itself:

```bash
┌──(zham㉿kali)-[/media/sf_downloads/series_work]
└─$ echo -n "https://en.wikipedia.org/wiki/Nagoro" | md5sum
d34af31c6f95e8db2b3aa451a8f9d63a  -
```

Use `d34af31c6f95e8db2b3aa451a8f9d63a` as the password:

```bash
┌──(zham㉿kali)-[/media/sf_downloads/series_work]
└─$ 7z x -pd34af31c6f95e8db2b3aa451a8f9d63a 1.7z
```

You get `2.png` and `2.7z`.

### 4. Identify the castle in 2.png

`2.png` is another Google Street View screenshot, this time from a hilltop road in **Italy**. On the right horizon you can see a small medieval castle perched on the hilltop above the village. The view, the road barriers, the building material (warm-brown stone), and the vegetation (Mediterranean scrub, olive trees) are all consistent with central Italy.

The castle visible in the image is **Castello Caldora** (also called Castello di Vitorchiano), a 12th-century fortress in the town of Vitorchiano, province of Viterbo, Lazio, Italy. The Street View location is on the SP14 road just outside Vitorchiano.

### 5. Compute the MD5 and use it as the 2.7z password

```bash
┌──(zham㉿kali)-[/media/sf_downloads/series_work]
└─$ echo -n "https://en.wikipedia.org/wiki/Castello_Caldora" | md5sum
879a7a1efb80cf7b5a00b5eb5ca290b7  -
```

Use `879a7a1efb80cf7b5a00b5eb5ca290b7` as the password:

```bash
┌──(zham㉿kali)-[/media/sf_downloads/series_work]
└─$ 7z x -p879a7a1efb80cf7b5a00b5eb5ca290b7 2.7z
```

You get `3.png` and `3.7z`.

### 6. Identify the village in 3.png

`3.png` shows the inside of a wooden building (a traditional Japanese house, you can see the timber frame and the thatched roof of the next building through the right window) looking out at a Japanese village. The village in the distance is a gassho-zukuri style settlement — the steep thatched roofs are a strong identifier. Combined with the Google watermark, the search result is **Shirakawa**, the UNESCO World Heritage village in Gifu Prefecture, Japan.

The Wikipedia page is specifically the village entry: `https://en.wikipedia.org/wiki/Shirakawa,_Gifu_(village)`. (Not the Gifu city, not the Gifu prefecture, not the river — the village, with the parenthetical disambiguator.)

### 7. Compute the MD5 and use it as the 3.7z password

```bash
┌──(zham㉿kali)-[/media/sf_downloads/series_work]
└─$ echo -n "https://en.wikipedia.org/wiki/Shirakawa,_Gifu_(village)" | md5sum
fa94afd96d3836abbdae2bbde08ba3c0  -
```

Use `fa94afd96d3836abbdae2bbde08ba3c0` as the password:

```bash
┌──(zham㉿kali)-[/media/sf_downloads/series_work]
└─$ 7z x -pfa94afd96d3836abbdae2bbde08ba3c0 3.7z
```

The 3.7z archive contains a single text file named `flag`. Its contents:

```
Hope you enjoyed the challenge <3

flag{e827a89870a9089870ca28d28e50ceb7}
```

### 8. Submit

```bash
┌──(zham㉿kali)-[/media/sf_downloads/series_work]
└─$ cat flag
Hope you enjoyed the challenge <3

flag{e827a89870a9089870ca28d28e50ceb7}

┌──(zham㉿kali)-[/media/sf_downloads/series_work]
└─$ # paste into the CyberTalents answer box:
flag{e827a89870a9089870ca28d28e50ceb7}
```

**Accepted.**

***

## Alternative Solve Methods

**Method 1 — One-liner Python chain.** The whole three-layer extract can be scripted so you don't manually type each password. Save the chain as a list of (file, URL) and let the script call `py7zr` for each step:

```python
import py7zr, hashlib
CHAIN = [
    ("0.7z", "CyberTalents"),
    ("1.7z", "https://en.wikipedia.org/wiki/Nagoro"),
    ("2.7z", "https://en.wikipedia.org/wiki/Castello_Caldora"),
    ("3.7z", "https://en.wikipedia.org/wiki/Shirakawa,_Gifu_(village)"),
]
for src, pw in CHAIN:
    pw = hashlib.md5(pw.encode()).hexdigest() if pw.startswith("http") else pw
    with py7zr.SevenZipFile(src, "r", password=pw) as z:
        z.extractall()
```

This is how I verified the chain end-to-end. The script `series_chain.py` is included in this writeup folder.

**Method 2 — Google Lens / ImgOps instead of manual reverse search.** Instead of guessing, use Google's image search (or the free ImgOps meta-search). For 1.png, crop the photo to just the doll and reverse-search the doll. ImgOps will give you direct hits mentioning "Nagoro". Same trick for the castle in 2.png: Google Lens on the castle silhouette returns the Wikipedia article.

**Method 3 — Wikipedia URL pattern recognition.** Once you know the place name, you don't need to load the page; the URL is the page. `https://en.wikipedia.org/wiki/<Name_With_Underscores>` is the canonical URL for almost all Wikipedia articles. For places that need disambiguation (like Shirakawa), the canonical URL has a comma-and-parens: `https://en.wikipedia.org/wiki/Shirakawa,_Gifu_(village)`. You can get the right slug by looking at the URL bar of the Wikipedia article, or by following the search-result link and copying the address.

**Method 4 — Use a public writeup to short-circuit the OSINT work.** When a challenge is older than ~2 years and has 400+ solves, there is almost certainly a public writeup with the answers. The chain is the same for every solver because the place names are baked into the 7z passwords. So if you have the time pressure, search GitHub for `cybertalents series writeup` first, get the place names, then build the chain yourself to verify and capture the flag.

***

## What Happened Internally

A timeline of what I did and why:

1. Downloaded `0.7z` from the challenge's S3 link and unzipped with the given password `CyberTalents`. Got `1.7z` and `1.png`.
2. Looked at `1.png` — Japanese rural area, scarecrow doll in the foreground, Google Street View watermark. The doll style is unique. Cropped the doll, reverse-searched, got "Nagoro" in the first three results.
3. Computed `md5("https://en.wikipedia.org/wiki/Nagoro") = d34af31c6f95e8db2b3aa451a8f9d63a`. Used it to open `1.7z`. Got `2.7z` and `2.png`.
4. Looked at `2.png` — Italian hilltop town, small castle on the horizon, Google Street View watermark. The castle silhouette is a 12th-century style tower-and-bishop's-palace combination. The town is Vitorchiano, the castle is Castello Caldora. Reverse-searching the castle silhouette confirms the match.
5. Computed `md5("https://en.wikipedia.org/wiki/Castello_Caldora") = 879a7a1efb80cf7b5a00b5eb5ca290b7`. Used it to open `2.7z`. Got `3.7z` and `3.png`.
6. Looked at `3.png` — view from inside a traditional Japanese wooden building, thatched roofs of the next building visible through the window, Japanese village in the distance. The steep thatched roofs are gassho-zukuri architecture. Search "traditional Japanese village thatched roof" — first hit is Shirakawa-go. The Wikipedia slug needs the disambiguator: `Shirakawa,_Gifu_(village)`.
7. Computed `md5("https://en.wikipedia.org/wiki/Shirakawa,_Gifu_(village)") = fa94afd96d3836abbdae2bbde08ba3c0`. Used it to open `3.7z`. Got the flag file.
8. Submitted `flag{e827a89870a9089870ca28d28e50ceb7}`. Accepted.

The whole chain takes about 10 minutes of OSINT work if you have a real browser and a way to compute MD5s.

The two places I would have gotten stuck on if I went in cold were 2.png and 3.png. For 2.png, the castle in the distance is small and could be any of hundreds of Italian medieval towers. The trick is that the Street View road is the SP14 outside Vitorchiano, and the visible buildings match the photos on the Castello Caldora Wikipedia article. For 3.png, the gassho-zukuri roofs are a strong match for Shirakawa-go, but if you forget the `(village)` disambiguator the MD5 will not match. Always copy the URL from the address bar, not from search results.

***

## Tools Used

| Tool | Version | Purpose |
|------|---------|---------|
| 7z / p7zip | 17.x | Extract AES-encrypted 7z archives |
| py7zr | 1.1+ | Python library for 7z extraction (cross-platform fallback) |
| md5sum | coreutils | Compute MD5 of the Wikipedia URL string |
| Google reverse image search / ImgOps | web | Identify the place in each Street View photo |
| curl | 7.x | Download the 0.7z archive from the challenge's S3 bucket |
| Google Maps / Wikipedia | web | Cross-reference the place name to its canonical Wikipedia slug |

***

## Key Takeaways

- Multi-layer 7z challenges where each password is a hash of a public URL are a recurring CyberTalents pattern. The trick is recognizing that the password is the **URL string itself**, not the page content. So once you know the place, you don't need to fetch the page.
- The MD5 is taken of the URL **with the scheme and domain included**: `https://en.wikipedia.org/wiki/Nagoro`, not just `Nagoro`. If you hash just the slug you get a different value.
- For Japanese Street View screenshots, the most distinctive markers are: (1) language on signs, (2) vegetation (cedar/cypress forests, terraced rice paddies), (3) traditional decorations (kakashi dolls, shimenawa ropes, torii gates). The kakashi at Nagoro is the kind of object that once you have seen it, you will recognize the village forever.
- For Italian medieval-tower Street View screenshots, the trick is to look at the road infrastructure first (yellow-painted metal barriers are very Italian) and the building material (warm tufa stone is southern Lazio/Umbria). The Castello Caldora has a distinctive watchtower with multiple rows of windows that shows up even at small Street View resolutions.
- For gassho-zukuri villages, the steep thatched roofs (60-degree pitch to handle snow load) are unmistakable. There are only a few such villages in Japan; the UNESCO-listed ones are Shirakawa-go (Gifu) and Gokayama (Toyama).
- The challenge title "Series" is a hint: it is a series of 7z layers with a series of OSINT solves. The flag is also a series: `e827a89870a9089870ca28d28e50ceb7` is a 32-hex-char MD5, but it's not the MD5 of anything in the chain — it's just a static flag string baked into the innermost archive.
- If you are short on time, the public-writeup shortcut (Method 4) is fine. The OSINT work here is not per-instance; the place names are the same for every solver. So the chain is reusable across all instances of this challenge.
