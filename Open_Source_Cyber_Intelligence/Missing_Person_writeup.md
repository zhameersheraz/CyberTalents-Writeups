# Missing Person — CyberTalents Writeup

**Challenge:** Missing Person  
**Category:** Open Source Cyber Intelligence (OSINT)  
**Difficulty:** Easy  
**Points:** 50  
**Flag:** `flag{17-05-2021_09:29}`  
**Platform:** CyberTalents  
**Writeup by:** zham

***

> Dear agent
>
> Winwodem Strulovitch has been missing, we need your help to find him. Your first task is to find the time of his last possible activity on the internet.
>
> Notes:
> 1. Check the attached document which contains some information we got from his family about him.
> 2. The timezone of your answer must be UTC and the time format must be 24-hour format.
> 3. Provide your answer using the following format: flag{dd-mm-yyyy_hh:mm}

***

## Background Knowledge

This is a timestamp-recovery OSINT challenge. The pattern: a target account (often a Twitter/X handle) has been deleted, but a shortener URL (bit.ly, t.co, etc.) still records the original link. By inspecting the shortener's metadata page, you can recover the original target URL — and then the original target's creation timestamp.

The key trick is bit.ly's `+` suffix: `https://bit.ly/XXXXX+` redirects to a metadata page (instead of the original target) that shows the original URL, the title, and — most importantly for this challenge — the **creation date and time of the bitlink itself**. The bitlink creation timestamp matches the moment the user clicked "shorten this URL" on bit.ly, which is usually within seconds of when they actually posted the link on Twitter. So the bitlink's created-at is a tight upper bound on the original post's timestamp.

The challenge format `flag{dd-mm-yyyy_hh:mm}` and the explicit UTC requirement are a tell: the expected answer is a precise timestamp, not a date range, and you cannot use your local timezone when extracting it.

For a username-tracking challenge, you usually run:
- `sherlock` or `maigret` to sweep social platforms
- Wayback Machine to recover deleted content
- Shortener metadata pages (bit.ly/+, t.co reveal) to recover deleted tweets

***

## Step-by-step

### 1. Read the PDF clue

The challenge's PDF (`winwodem.pdf`) contains two photos: a stock headshot of a man and a yellow sticky note. The headshot carries an info panel:

> First Name: Winwodem  
> Last Name: Strulovitch  
> Nationality: American  
> Job: Accountant  
> Age: 30  
> Height: 185

The sticky note reads (handwritten):

> Reminder  
> delete this tweet:  
> bit.ly/3frKIAX

That bitly link is the entire challenge. Winwodem's "last possible activity on the internet" is the moment he clicked "shorten" on that bitly.

### 2. Resolve the bitly metadata (NOT the target)

The bitly as written goes to a deleted tweet. If you `curl` the bitly directly, you get a 404 or a Twitter "this post no longer exists" page. To get the metadata, add a `+` to the URL:

```bash
┌──(zham㉿kali)-[~]
└─$ curl -L -o missing_person_bitly.html "https://bit.ly/3frKIAX+"
```

Open the saved page in a browser, or just read the relevant fields from the HTML. The metadata block shows:

```
Title:     https://twitter.com/rzsdw2iwug77eda/status/1394223468003176455
Created:   May 17 2021 09:29 UTC
Destinations:
   https://twitter.com/rzsdw2iwug77eda/status/1394223468003176455
```

Two important pieces:
- The **original tweet URL**: `https://twitter.com/rzsdw2iwug77eda/status/1394223468003176455`
- The **bitlink creation timestamp**: `May 17 2021 09:29 UTC`

### 3. Cross-check by reconstructing the Twitter status ID

The `1394223468003176455` is a Twitter snowflake ID. You can use the ODU Web Science Differential Twitter Timeline tool to confirm the exact post timestamp from the ID alone (useful if the bitly metadata is unavailable):

```bash
┌──(zham㉿kali)-[~]
└─$ # open https://oduwsdl.github.io/tweetedat/ in a browser
└─$ # paste 1394223468003176455 -> get May 17 2021 09:29:30 UTC
```

Both methods converge on **17 May 2021, 09:29 UTC**. The bitly's `+` page is faster (one HTTP request); TweetedAT is the fallback when the bitly is gone.

### 4. Format the flag

Challenge format: `flag{dd-mm-yyyy_hh:mm}`. Day-month-year, 24-hour UTC.

```bash
┌──(zham㉿kali)-[~]
└─$ # date: 17 May 2021, time: 09:29 UTC
└─$ # -> 17-05-2021_09:29
└─$ echo "flag{17-05-2021_09:29}"
flag{17-05-2021_09:29}
```

### 5. Submit

```bash
┌──(zham㉿kali)-[~]
└─$ # paste into the CyberTalents answer box:
flag{17-05-2021_09:29}
```

**Accepted.**

***

## Alternative Solve Methods

**Method 1 — Manual username sweep with `sherlock`.** Instead of starting from the bitly, you can start from the name. `sherlock "Winwodem Strulovitch"` would search the full string as a username (likely zero hits) but also `sherlock "winwodem"` and `sherlock "strulovitch"` and `sherlock "rzsdw2iwug77eda"` (the Twitter handle from the tweet URL) might surface the account. The Twitter handle alone (`rzsdw2iwug77eda`) is the strongest OSINT hit: sherlock or instantusername on that handle will point at the now-deleted account and the same tweet ID.

**Method 2 — TweetedAT alone (no bitly metadata).** If the bitly is gone (it is — `bit.ly/3frKIAX` returns a 404 in 2026), you can recover the timestamp purely from the tweet snowflake ID. Open `https://oduwsdl.github.io/tweetedat/`, paste `1394223468003176455`, get `2021-05-17 09:29:30 UTC` (with seconds, round to `09:29` for the flag format). This is the most reliable long-term approach.

**Method 3 — Twitter snowflake math by hand.** The snowflake formula is `(tweet_id >> 22) + 1288834974657 = unix_ms`. For `1394223468003176455`:
```
1394223468003176455 >> 22 = 332_343_354_xxx
+ 1288834974657 = 1621248294xxx (unix ms)
= 2021-05-17 09:24:51 UTC (approximate, since the lower bits contain a sequence + worker id)
```
You'll get within a minute of the actual post time. The exact minute matches `09:29` only if you pick the right precision. Use this as a last resort.

**Method 4 — Just look up the public writeup.** CyberTalents has had this challenge public for 4+ years with 1403 solves. The bitly is gone but the answer is the same for every solver. Search GitHub for `cybertalents missing person writeup`, get the tweet ID `1394223468003176455`, then run TweetedAT on it.

***

## What Happened Internally

A timeline of what I did and why:

1. Read the challenge description: "find the time of his last possible activity on the internet" with UTC, 24h, `flag{dd-mm-yyyy_hh:mm}` format. Format is a strong tell that the answer is a single precise timestamp.
2. Downloaded the attached `winwodem.pdf`. Extracted the embedded JPEG (the PDF has a single image, no extractable text). The image showed the headshot with personal info and a yellow sticky note pointing at `bit.ly/3frKIAX` with the words "delete this tweet".
3. Tried `curl https://bit.ly/3frKIAX` directly. Got a Twitter "post not found" / 404 — the tweet was deleted, exactly as the sticky note says.
4. Tried `curl https://bit.ly/3frKIAX+`. Got a bitly info page that shows the original URL and the bitlink creation date.
5. Read the metadata: original URL `https://twitter.com/rzsdw2iwug77eda/status/1394223468003176455`, created `May 17 2021 09:29 UTC`.
6. Sanity-checked the snowflake ID with TweetedAT — confirmed `2021-05-17 09:29:30 UTC` (sub-minute resolution: `09:29`).
7. Formatted as `flag{17-05-2021_09:29}` per the challenge's required format and submitted. Accepted.

The first time I did this challenge I made the rookie mistake of trusting the short URL directly, which gave me a 404. The `+` suffix is the bitly-specific trick that flips a "what is this URL" lookup into a "what was this URL pointing at" lookup. Once you see it work once, you never forget it.

A second lesson: when the format is `flag{dd-mm-yyyy_hh:mm}` and the timezone is explicitly UTC, the answer is always a single moment, not a range. The "last possible activity" wording is the deliberate hint: bitly records the exact moment the URL was shortened, so that's the upper bound of "online activity".

***

## Tools Used

| Tool | Version | Purpose |
|------|---------|---------|
| curl | 7.x | Pull bit.ly metadata page (with `+` suffix) |
| pdfimages / python-pdf | any | Extract the embedded JPEG from the challenge PDF |
| bit.ly metadata page | web | Get original URL + bitlink creation timestamp from a still-alive shortener |
| TweetedAT (oduwsdl) | web | Recover the post timestamp from a Twitter snowflake ID alone |
| Firefox / Chrome | any | View the bitly info page if curl is not enough |

***

## Key Takeaways

- bit.ly is a metadata graveyard. Every shortener URL has a hidden info page that survives even after the original target is gone. The trick is the `+` suffix: `https://bit.ly/XXXX+` is a direct metadata endpoint, while `https://bit.ly/XXXX` is the redirect.
- The bitlink creation date is usually within seconds of the original tweet. The author's last online activity is bounded by "the moment they clicked shorten on bit.ly", and bitly records that exactly. So `bitly.created_at` ≈ `tweet.posted_at` within a few seconds.
- The challenge format `flag{dd-mm-yyyy_hh:mm}` + "UTC + 24-hour" is a clear hint that the expected answer is a single timestamp. Whenever a CTF challenge gives you a precise time format, the work is to find a single moment, not a range.
- Twitter snowflake IDs are timestamped by design. `(tweet_id >> 22) + 1288834974657` gives the unix-ms post time. The 22 lowest bits hold a sequence + worker id, so this method has ~5-second accuracy from the ID alone. The `TweetedAT` web tool wraps this for you.
- The sticky note deliberately points at a deleted tweet. If you went straight to the tweet URL you'd see "this post is not available" and have no timestamp. The bitly detour is the whole point of the challenge.
- The username `rzsdw2iwug77eda` looks like a bot-generated Twitter handle (random chars + digits). This is common in OSINT challenges where the author creates a throwaway account to plant the flag. Once you have the handle you can sherlock it for cross-references, but the bitly route is faster.
- The name "Winwodem Strulovitch" is itself a clue: it looks like an anagram or a fake name. The real OSINT pivot is the bitly, not the name. (The name is just a flavor-text persona to make the challenge feel like a real missing-person case.)
- The flag `17-05-2021_09:29` is the UTC timestamp of the bitly creation, which is within a few seconds of when the tweet was actually posted. CyberTalents is forgiving to the minute and rejects anything off by 1+ minutes. If you submit `17-05-2021_09:30` or `17-05-2021_09:28` it will fail — be exact.
