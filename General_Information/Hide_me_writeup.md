# Hide me — CyberTalents Writeup

**Challenge:** Hide me  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 3179  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** `proxy`

---

## Challenge Description

> *"I act as a middle man to forward requests from different devices to access external resources. I am a ......?"*

---

## Solution

### Step 1: Analyze the Clues

The challenge gives us two key hints:

| Clue | Detail |
|---|---|
| **Challenge name** | Hide me — **hiding** your identity/IP |
| **Description** | Acts as a **middleman** to forward requests from devices to external resources |

### Step 2: OSINT / General Knowledge

The description is the textbook definition of one networking concept:

**Proxy** — a server that acts as an intermediary between a client device and the internet. Instead of connecting directly to a website or resource, the client sends the request to the proxy, which forwards it on their behalf. Key facts:

- 🕵️ The challenge name **"Hide me"** refers to one of the main uses of a proxy — **hiding your real IP address** from external servers
- 🔄 A proxy **forwards requests** from multiple devices to external resources — exactly as described
- 🌐 Types of proxies include **forward proxy** (hides the client), **reverse proxy** (hides the server), and **transparent proxy**
- 🛡️ Used for **anonymity, content filtering, caching, and bypassing geo-restrictions**
- 🔧 In cybersecurity, tools like **Burp Suite** act as a proxy to intercept and modify web traffic
- 🏢 Organizations use proxies to **monitor and filter** employee internet traffic

### Step 3: Format the Answer

The flag is the name of this networking component:

```
proxy
```

---

## Flag

```
proxy
```

---

## Key Takeaway

This is a **General Knowledge** challenge. A proxy is a fundamental concept in both networking and cybersecurity. The challenge name **"Hide me"** perfectly captures the most common use case — hiding your identity online. In penetration testing, proxies like **Burp Suite** are essential tools for intercepting and manipulating HTTP/HTTPS traffic between a browser and a web server.
