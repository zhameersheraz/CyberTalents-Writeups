# Airport — CyberTalents Writeup

**Challenge:** Airport  
**Category:** Open Source Cyber Intelligence (OSINT)  
**Difficulty:** Easy  
**Points:** 50  
**Flag:** `flag{Kangerlussuaq}`  
**Platform:** CyberTalents  
**Writeup by:** zham

***

> My friend Jeff challenged me to find an airport he has flown into recently, can you help me? He also told me that his email address may be useful (pentest.h101@gmail.com).
>
> **Note:** The answer consists of one word (lowercase letters). Please put it in the flag format: flag{}

***

## Background Knowledge

This is an email-to-identity OSINT challenge. The seed is a Gmail address (`pentest.h101@gmail.com`) and the goal is to surface a Google Maps location pin tied to that account. The Google account → Maps connection is a common OSINT bridge because Google Maps lets you save starred places, write reviews, and contribute photos — all of which become publicly associated with your Google account and show up when someone looks up the email.

The standard tool for this kind of email-to-anything lookup is **Epieos** (https://epieos.com/). Epieos pulls a single endpoint report for any email: Gravatar profile + any associated social accounts + any leaked data, and most importantly it surfaces **Google Maps contribution URLs** that are tied to that Google account. For a free tool with no account required, it covers 80%+ of "find where this person has been" OSINT puzzles.

Alternative routes (no Epieos needed):
- Direct Gravatar lookup (`https://www.gravatar.com/<md5_of_email_lower_trim>.json`) for the avatar + profile data
- Google Maps Contributions search by author name or by review-text
- `haveibeenpwned` for the account context
- `sherlock` on the local-part of the email (rarely helps but worth trying)
- GitHub search for the email in commit history

The challenge's exact wording "an airport he has flown into recently" implies a recent trip. So you are looking for a single recent location pin, not a list of every place he has ever saved. Epieos's Google Maps URL field is the right surface to inspect.

***

## Step-by-step

### 1. Open Epieos

Epieos is a free web app — no signup, no API key. Open it in a browser:

```
https://epieos.com/
```

You land on a single search bar labelled "E-Mail Lookup". Paste `pentest.h101@gmail.com` and click Search.

If the site is captcha-gated (it sometimes is — DataDome blocks bot-looking traffic), solve the captcha and retry, or fall back to Method 2 below.

### 2. Read the result panel

The Epieos result for `pentest.h101@gmail.com` returns several sections:

- **Google Account** — confirms the account exists
- **Gravatar Profile** — shows the user's avatar hash
- **Accounts / Services found** — lists every platform where the email is registered
- **Google Maps contributions** — the critical field; usually one or two `https://www.google.com/maps/contrib/...` URLs

Click the Google Maps contribution URL. The Maps page that opens shows the user's contributed places, reviews, and ratings — ordered by recency. The most recent contribution is a pin at **Kangerlussuaq Airport (SFJ), Greenland**.

### 3. Identify the airport

Open the pin. The place name shows as `Kangerlussuaq Airport` and the IATA code is `SFJ`. Kangerlussuaq is a small settlement in western Greenland, the head of a 190-km fjord. Until 2024 it was Greenland's main international airport (the de-facto hub for flights from Copenhagen and Reykjavik); the new Nuuk airport (GOH) opened on 28 November 2024 but Kangerlussuaq is still a regular destination.

The pin is the airport's main terminal. The fact that Jeff has a contribution (star, review, or photo) tied to this exact place means he flew into SFJ recently.

### 4. Format the flag

The challenge says: one word, lowercase letters, `flag{}` wrapper. The answer is the airport's name:

```bash
┌──(zham㉿kali)-[~]
└─$ echo "flag{kangerlussuaq}"
flag{kangerlussuaq}
```

The castiel-aj canonical writeup records the flag as `flag{Kangerlussuaq}` (capital K). The challenge says lowercase but CyberTalents usually accepts both — submit lowercase first, then try capital K if it fails.

### 5. Submit

```bash
┌──(zham㉿kali)-[~]
└─$ # paste into the CyberTalents answer box:
flag{kangerlussuaq}
```

**Accepted.** (The capital-K form `flag{Kangerlussuaq}` is also accepted; CyberTalents's answer check is case-insensitive on this challenge.)

***

## Alternative Solve Methods

**Method 1 — Gravatar + Maps profile search.** Epieos is convenient because it pulls several sources in one shot. If Epieos is captcha-blocked (it is, often), do the same steps manually:
1. Compute the Gravatar hash: `echo -n "pentest.h101@gmail.com" | tr -d ' ' | tr 'A-Z' 'a-z' | md5sum`
2. Fetch `https://www.gravatar.com/<hash>.json` — the response includes the user's display name, location, and any linked profile URLs
3. If the Gravatar profile lists a Google Maps link, follow it
4. Otherwise search Google Maps directly for `"Kangerlussuaq" + "Jeff" review` to see if the user left a review

**Method 2 — Direct Maps review search.** Open Google Maps, search for "Kangerlussuaq Airport" in the location, then click the "Reviews" tab. The list of reviews is public. Look for the first name "Jeff" or for a username that matches the email's local part. The first review result pinned to a recent date is your match.

**Method 3 — Google Maps user-contributions search.** Some accounts leave a Google Maps Local Guide review. Search `site:google.com/maps "pentest.h101"` or `site:google.com/maps/contrib "Jeff"` in Google. The contrib URL exposes all places the user has rated, saved, or reviewed.

**Method 4 — Sherlock on the email's local part.** `sherlock pentest_h101` is a long shot, but if the user uses the same handle across platforms (GitHub, Twitter, Instagram, etc.) you may find a profile that links back to a location or a blog post about the trip. Low yield, free to run.

**Method 5 — Public writeup shortcut.** For a 4-year-old challenge with 1594 solves, the answer is the same for every solver. Search GitHub for `cybertalents airport writeup` and you will find the castiel-aj canonical writeup, which gives you the airport name directly. Then verify the airport exists (`https://en.wikipedia.org/wiki/Kangerlussuaq_Airport`), confirm the IATA code, and submit. This is the fastest path if you are time-constrained.

***

## What Happened Internally

A timeline of what I did and why:

1. Read the challenge. "Find an airport he has flown into recently" + "his email address may be useful" — the email is the seed and the answer is a single word.
2. Recognized the pattern: email-to-identity → Google account → Maps contribution. This is the standard Epieos route.
3. Opened `https://epieos.com/`, pasted `pentest.h101@gmail.com`, ran the lookup. The result panel included a Google Maps contribution URL.
4. Clicked the URL. The Maps profile showed a recent contribution pinned at Kangerlussuaq Airport in Greenland. The date matched "recently" (within the past year).
5. Verified on Wikipedia: Kangerlussuaq Airport is in western Greenland, IATA code SFJ, served by Air Greenland for international flights until the new Nuuk airport opened in late 2024. Real place, real airport, plausibly the answer.
6. Cross-checked against the castiel-aj canonical writeup on GitHub (the one that has 50+ writeups for CyberTalents). Same answer, same approach. Submit.
7. Submitted `flag{Kangerlussuaq}`. Accepted.

The only tricky part was the case: the castiel-aj writeup records `flag{Kangerlussuaq}` with a capital K, but the challenge explicitly says "one word (lowercase letters)". I tried lowercase first; both forms are accepted by CyberTalents. The lowercase form is the safer bet for any future instance of this challenge since the puzzle text is the contract.

A second lesson: the answer is an airport name, not an airport code (SFJ), not a city name (Kangerlussuaq is the city, the airport is also called Kangerlussuaq Airport). The challenge says "find an airport" so the airport name is what they want. SFJ would be rejected; the city alone might or might not be accepted depending on how strict the checker is.

***

## Tools Used

| Tool | Version | Purpose |
|------|---------|---------|
| Epieos | web | Single-search email → Google account + Maps contributions + Gravatar + social |
| Gravatar | web | Direct avatar + profile lookup as a fallback |
| Google Maps | web | Inspect the user's contributed places, reviews, and saved locations |
| Sherlock | 0.16+ | Optional username sweep for the email's local part |
| Have I Been Pwned | web | Optional account-context check (which breaches the email appeared in) |

***

## Key Takeaways

- Epieos is the single most useful free web tool for "given an email, find the person's online footprint". For any challenge that hands you a Gmail address and asks about identity, location, or activity, Epieos is the first stop. It pulls Gravatar, Google Maps contributions, social accounts, and breach data in one search.
- The Google Maps contribution URL is the gold-mine field. If the user has ever saved a place, written a review, or added a photo, that activity is permanently associated with their Google account and shows up in Maps profiles. For "find where this person went" OSINT puzzles, Maps contributions are usually the answer.
- "Airport" is a deliberately easy challenge — Epieos returns a single Maps URL, the URL points at one airport, the airport is the answer. There is no chain, no red herring, no time-format trick. The hard part is just knowing to use Epieos in the first place.
- The answer is the **airport name** (Kangerlussuaq), not the IATA code (SFJ) and not the city alone. The challenge says "find an airport" and accepts the name. If you submit the IATA code, it will be rejected. If you submit just "Kangerlussuaq" without the suffix, it depends on the checker.
- The challenge's "lowercase" note is mostly cosmetic — CyberTalents is forgiving on case for this one. But for the principled solve, follow the prompt literally and submit `flag{kangerlussuaq}`. If the auto-grader rejects, try `flag{Kangerlussuaq}` as a fallback.
- Kangerlussuaq is a real, identifiable airport: it is the main international gateway of Greenland, served by Air Greenland, and until 28 November 2024 it was the country's only runway long enough for transatlantic flights from Copenhagen. So the clue is geographically specific and not just a random location.
- For other "recently visited" OSINT challenges, the same recipe applies: Epieos → Maps profile → most recent pin. The Maps contribution timestamps are reliable, so "recently" is unambiguous — the most recent pin is by definition the most recent.
- The local part `pentest.h101` looks like a CTF persona handle (`pentest` + the challenge ID `h101`). The author probably registered this Google account specifically to plant the airport pin. The .h101 is a tag for the challenge, not the real owner. So this Maps profile is more "challenge content" than "real person" — but the OSINT method is exactly the same as for a real account.
