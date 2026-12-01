# lineq — CyberTalents Writeup

**Challenge:** lineq  
**Category:** Cryptography  
**Difficulty:** Medium  
**Points:** 100  
**Solves:** 856  
**Platform:** CyberTalents  
**Writeup by:** zham  
**Flag:** FLAG{M0DUL4R_4LG3BR4_EeZ}  

---

## Description

"Can you solve some equations for us?"

**Hint:** For modular inverse function, use `from``Crypto.Util.number``import inverse`

**FLAG Format:** `FLAG{``flagbody``}`

## Solution

### Step 1: Download the Challenge File

The challenge provides a link to a `.txt` file. I downloaded it using `curl` in Kali:

![Terminal session showing the solve](assets/lineq/session.png)

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ curl -O https://dr-hubchallenges.s3.us-west-2.amazonaws.com/Crypto/lineq.txt    
  % Total    % Received % Xferd  Average Speed  Time    Time    Time  Current    
                                 Dload  Upload  Total   Spent   Left  Speed    
100  1911  100  1911    0      0   1833      0  0:00:01  0:00:01  --:--:--  1834    
     
```

Opening the file shows 25 modular linear equations plus a final line telling us how to build the flag:

```bash
     
15345857135052644158 * x[0] mod 15914389274045831441 = 10753153698913165324    
10107862342967460188 * x[1] mod 12471333000718257439 = 8412981602133999892    
...    
48041058474113494490 * x[24] mod 15964574501738046999 = 9808705001033677355    
The flag is chr(x[0]%256)+chr(x[1]%256)+...    
     
```

Each equation is of the form:

```bash
     
a × x[i] ≡ b (mod m)    
     
```

And the last line tells us to convert each solved `x[``i``]` modulo 256 into an ASCII character to build the flag.

### Step 2: Understand the Math

To solve `a × x ≡ b (mod m)`, we multiply both sides by the **modular inverse** of `a`:

```bash
     
x = b × a⁻¹  (mod m)    
     
```

The modular inverse `a⁻¹` is the number satisfying `a × a⁻¹ ≡ 1 (mod m)`.
It only exists when `gcd``(``a, m) = 1`, which holds for all 25 equations here.
It is found efficiently using the **Extended Euclidean Algorithm**.

### Step 3: Write the Solver

I created the script using `nano`:

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ nano lineq_solver.py    
     
```

Then typed in the following script and saved it with `Ctrl+O` → `Enter` → `Ctrl+X`:

```bash
     
#!/usr/bin/env python3    
"""    
CyberTalents - lineq (Cryptography, Medium)    
Solves: a * x[i] mod m = b  =>  x[i] = b * modinv(a, m) mod m    
Flag:   chr(x[0]%256) + chr(x[1]%256) + ...    
Usage:  python3 lineq_solver.py lineq.txt    
"""    
     
import sys    
import re    
     
def extended_gcd(a, b):    
    if a == 0:    
        return b, 0, 1    
    g, x, y = extended_gcd(b % a, a)    
    return g, y - (b // a) * x, x    
     
def modinv(a, m):    
    g, x, _ = extended_gcd(a % m, m)    
    if g != 1:    
        raise ValueError(f"No modular inverse: gcd({a}, {m}) = {g}")    
    return x % m    
     
def solve(text):    
    pattern = re.compile(    
        r'(\d+)\s*\*\s*x\[(\d+)\]\s*mod\s*(\d+)\s*=\s*(\d+)'    
    )    
    results = {}    
    for line in text.splitlines():    
        match = pattern.search(line)    
        if not match:    
            continue    
        a, idx, mod, b = int(match[1]), int(match[2]), int(match[3]), int(match[4])    
        x = (b * modinv(a, mod)) % mod    
        results[idx] = x    
        print(f"x[{idx:2d}] = {x:>25}   x%256 = {x%256:3d}   chr = {repr(chr(x%256))}")    
     
    flag = ""    
    for i in range(max(results) + 1):    
        flag += chr(results[i] % 256)    
     
    print(f"\n{'='*50}")    
    print(f"FLAG: {flag}")    
    print(f"{'='*50}")    
     
if __name__ == "__main__":    
    with open(sys.argv[1]) as f:    
        solve(f.read())    
     
```

### Step 4: Run the Solver

```bash
     
┌──(zham㉿kali)-[/media/sf_downloads]    
└─$ python3 lineq_solver.py lineq.txt    
x[ 0] =              884347010118   x%256 =  70   chr = 'F'    
x[ 1] =              243454231628   x%256 =  76   chr = 'L'    
x[ 2] =              251115861313   x%256 =  65   chr = 'A'    
x[ 3] =              620439665223   x%256 =  71   chr = 'G'    
x[ 4] =              660854612347   x%256 = 123   chr = '{'    
x[ 5] =              288328791117   x%256 =  77   chr = 'M'    
x[ 6] =             1091116393776   x%256 =  48   chr = '0'    
x[ 7] =              694682674244   x%256 =  68   chr = 'D'    
x[ 8] =              557228241237   x%256 =  85   chr = 'U'    
x[ 9] =              151400936268   x%256 =  76   chr = 'L'    
x[10] =               87967173684   x%256 =  52   chr = '4'    
x[11] =              598250188370   x%256 =  82   chr = 'R'    
x[12] =              121741902175   x%256 =  95   chr = '_'    
x[13] =              969297639732   x%256 =  52   chr = '4'    
x[14] =              616092064844   x%256 =  76   chr = 'L'    
x[15] =              632012007751   x%256 =  71   chr = 'G'    
x[16] =              105156282675   x%256 =  51   chr = '3'    
x[17] =              431757420098   x%256 =  66   chr = 'B'    
x[18] =              845290633298   x%256 =  82   chr = 'R'    
x[19] =              451136656692   x%256 =  52   chr = '4'    
x[20] =              641944243039   x%256 =  95   chr = '_'    
x[21] =              908110789957   x%256 =  69   chr = 'E'    
x[22] =              755167039589   x%256 = 101   chr = 'e'    
x[23] =              482982309978   x%256 =  90   chr = 'Z'    
x[24] =              492716292733   x%256 = 125   chr = '}'    
==================================================    
FLAG: FLAG{M0DUL4R_4LG3BR4_EeZ}    
==================================================    
     
```

### Alternative Method: CyberChef (No Coding Required)

You can also solve each equation individually using **CyberChef** at https://gchq.github.io/CyberChef/ — useful if you want to verify a single value without writing a script.

**Steps:**

1. Go to CyberChef and search for the **"Python Evaluator"** operation and drag it into the recipe

2. In the recipe box, enter the following — replacing the three numbers with values from whichever equation you want to check:

```bash
     
a = 15345857135052644158    
m = 15914389274045831441    
b = 10753153698913165324    
x = (b * pow(a, -1, m)) % m    
return chr(x % 256)    
     
```

3. Click **Bake** — CyberChef outputs the character for that equation (e.g. `F` for x[0])

4. Repeat for each of the 25 equations and concatenate all the characters to get the full flag

**Note:** This is slower than the automated script (25 manual steps vs. one run), but it's a great way to understand what the script is doing under the hood, one equation at a time.

## Key Takeaways

This challenge is a direct application of **modular arithmetic** — one of the core building blocks of modern cryptography (used in RSA, Diffie-Hellman, ECC, and more). The key insight is recognising that `a × x ≡ b (mod m)` is solved by multiplying both sides by the modular inverse of `a`, found using the Extended Euclidean Algorithm. The challenge name `lineq` (linear equations) and the hint pointing to `inverse` make this the intended approach. Once the solver is written, all 25 unknowns are cracked instantly, spelling out **M0DUL4R_4LG3BR4_EeZ** — "Modular Algebra Easy" in leet speak.
