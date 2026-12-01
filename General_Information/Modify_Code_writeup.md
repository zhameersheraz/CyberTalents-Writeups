# Modify Code — CyberTalents Writeup

**Challenge:** Modify Code  
**Category:** General Information  
**Difficulty:** Easy  
**Points:** 50  
**Solves:** 5557  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** obfuscation  

---

## Description

*"Change code from one form to another to prevent attacker from understanding it"*

## Solution

### Step 1: Analyze the Clues

The challenge gives us two very clear hints:

| Clue | Detail |
|---|---|
| "Change code from one form to another" | The code is transformed into a different representation |
| "to prevent attacker from understanding it" | The goal is to hide the meaning or logic of the code |

### Step 2: General Knowledge / OSINT

This is a fundamental cybersecurity terminology challenge. The description maps directly to a well-known technique used by both defenders and malware authors.

Breaking it down:

- **"Change code from one form to another"** — the original source code is deliberately rewritten or scrambled into an equivalent but unreadable form
- **"prevent attacker from understanding it"** — the transformed code still functions the same way, but its logic becomes very difficult to reverse-engineer or analyze
This is the textbook definition of **Obfuscation**.

**Common obfuscation techniques:**

- 🧩 **Variable renaming** — replacing meaningful names like `username` with meaningless ones like `a1b2c3`
- 🧩 **String encoding** — hiding readable strings using Base64 or hex (like the `\x` hex encoding in the *This is Sparta* challenge)
- 🧩 **Control flow flattening** — restructuring code logic so it is nearly impossible to follow
- 🧩 **Dead code insertion** — adding fake, non-functional code to confuse analysts
- 🧩 **Packing/compression** — compressing executables so the real payload is only revealed at runtime
The challenge name **"Modify Code"** directly describes the act of obfuscation — modifying code into another form while preserving its functionality, purely to make it harder to understand.

### Step 3: Format the Answer

The flag is the name of the technique:

```bash
     
obfuscation    
     
```

## Key Takeaways

This is a **General Knowledge** challenge testing foundational security terminology. **Obfuscation** is widely used in both legitimate software (to protect intellectual property) and malicious software (to evade antivirus detection and analysis). Recognizing obfuscated code is a core skill for any malware analyst or reverse engineer.

## Flag

```bash
     
obfuscation    
     
```
