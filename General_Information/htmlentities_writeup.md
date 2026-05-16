# htmlentities — CyberTalents Writeup

**Challenge:** htmlentities  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 5048  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `False`

---

## Challenge Description

> *"True or False, htmlentities (convert special characters to its html entity) can't be exploited to run XSS payload?"*

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us a True or False question about a PHP security function:

| Clue | Detail |
|---|---|
| **Function** | `htmlentities()` — converts special characters to HTML entities |
| **Question** | Can it **still** be exploited to run XSS payloads? |

### Step 2: Understanding the Vulnerability

At first glance, `htmlentities()` seems like a solid XSS defense — it converts dangerous characters like `<`, `>`, `"`, and `&` into safe HTML entities:

| Character | HTML Entity |
|---|---|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `"` | `&quot;` |
| `&` | `&amp;` |

However, `htmlentities()` **can still be bypassed** in several real-world scenarios:

- ⚠️ **Wrong charset** — if the charset parameter is not correctly set (e.g. not using UTF-8), multi-byte character attacks can bypass it
- ⚠️ **JavaScript context** — if the output is placed inside a `<script>` tag or JavaScript event handler, HTML encoding does not protect against XSS
- ⚠️ **Attribute context without quotes** — if output is placed in an HTML attribute without surrounding quotes, it can still be exploited
- ⚠️ **DOM-based XSS** — if the encoded value is later decoded and used in JavaScript's `innerHTML` or `eval()`, the encoding is bypassed entirely
- ⚠️ **Missing `ENT_QUOTES` flag** — by default, `htmlentities()` does not encode single quotes (`'`), which can be exploited in attributes using single quotes

### Step 3: Format the Answer

The statement says `htmlentities()` **can't** be exploited — this is **False**, because it can be bypassed in the scenarios above:

```
False
```

---

## Flag

```
False
```

---

## Key Takeaway

This is a **General Knowledge / Web Security** challenge. `htmlentities()` is a common but **misunderstood** defense against XSS. It provides protection in basic HTML contexts but fails in JavaScript contexts, DOM-based XSS, and when misconfigured. The correct approach to XSS prevention is **context-aware output encoding** — using the right encoding for the right context (HTML, JavaScript, URL, CSS) — not relying on a single function for all cases.
