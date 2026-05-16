# one click — CyberTalents Writeup

**Challenge:** one click  
**Category:** General Information  
**Difficulty:** Basic  
**Points:** 25  
**Solves:** 3092  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `CSRF`

---

## Challenge Description

> *"Type of malicious exploit of a website where unauthorized commands are submitted from a user that the web application trusts."*

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| **Challenge name** | one click — CSRF is also known as a **one-click attack** |
| **Description** | Unauthorized commands submitted from a **trusted user** of the web application |

### Step 2: OSINT / General Knowledge

The description is the textbook definition of one of the OWASP Top 10 vulnerabilities:

**CSRF** (Cross-Site Request Forgery) — a web attack where a malicious website tricks an authenticated user into unknowingly sending unauthorized requests to a web application they are already logged into. Key facts:

- 🖱️ Also called a **one-click attack** or **session riding** — which is exactly why the challenge is named "one click"
- 🎭 The attack works because the web application **trusts the user's browser** — it cannot tell the difference between a legitimate request and a forged one
- 📧 A common delivery method is a **malicious link in an email** — the victim clicks it while logged into a bank, and their account performs an action without knowing
- 🔐 Example: A victim is logged into their bank. They visit a malicious site that silently sends a request to transfer money — the bank trusts the request because the victim is authenticated
- 🛡️ Defenses include **CSRF tokens**, **SameSite cookies**, and **checking the Referer header**
- 📋 CSRF is listed in the **OWASP Top 10** as one of the most critical web application security risks

### Step 3: Format the Answer

The flag is the abbreviation of this attack type:

```
CSRF
```

---

## Flag

```
CSRF
```

---

## Key Takeaway

This is a **General Knowledge / Web Security** challenge. CSRF is one of the most important web vulnerabilities to understand — it exploits the **trust** a web application has in an authenticated user's browser. The challenge name **"one click"** is a direct reference to CSRF's nickname as a one-click attack. Understanding CSRF and how to defend against it (CSRF tokens, SameSite cookies) is essential knowledge for any web security professional.
