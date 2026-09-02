# Th3 Factor — CyberTalents Writeup

**Challenge:** Th3 Factor  
**Category:** Cryptography  
**Difficulty:** Medium  
**Points:** 100  
**Flag:** `flag{H0p3_Y0u_3nj0y3d_y0ur_f4ct0r1z4t10n}`  
**Platform:** CyberTalents  
**Writeup by:** zham  

## Description

> I guess my code looks normal right?

The challenge ships a RAR archive at `https://dr-hubchallenges.s3.us-west-2.amazonaws.com/Crypto/F4c70r5_Challenge.rar`. Inside are two files: a Python script `chall.py` that prints the RSA parameters, and `output.txt` containing the actual `n`, `e`, and `c` produced by that script.

## Hints

- The challenge is named "Th3 Factor" and the file is `F4c70r5_Challenge.rar` — "factors" in leetspeak. The whole theme is factoring.
- The description "I guess my code looks normal right?" hints that the RSA key generation is deliberately weak in a non-obvious way.
- The two primes are 4096 bits each, so the modulus is 8192 bits. The bit length looks safe, but a 4096-bit RSA key can still be broken if the primes are not independent.

## Background Knowledge

This is a textbook **Fermat factorization** attack. The trick is to make `p` and `q` very close together. If `q = p + k` for a small `k`, then `n = p * q = p * (p + k) = p^2 + kp`. Fermat's method writes `n = a^2 - b^2 = (a-b)(a+b)`, so it walks `a` upward from `ceil(sqrt(n))` and checks whether `a^2 - n` is a perfect square. When the primes are close, `a - sqrt(n) ≈ k/2` and the loop finishes in roughly `k/2` iterations. With `k` small (here, `k` is a handful at most), the factorization is instant.

The vulnerable `chall.py` is:

```python
p = getPrime(4096)
tmp = p + 1
while True:
    if gmpy2.is_prime(tmp):
        q = tmp
        break
    tmp += 1
```

`q` is the first prime strictly greater than `p`. The gap between consecutive 4096-bit primes averages around `355` for numbers of that size, so `k = q - p` is on the order of a few hundred. Fermat's method walks `a` from `ceil(sqrt(n))` upward, so it converges in `k/2 ≈ 100-200` iterations. In this challenge the gap happened to be zero (the very first `tmp = p+1` was already prime), so the factorization closed in a single step.

## Walkthrough

### Step 1: Download the archive

```text
┌──(zham㉿kali)-[~/Downloads]
└─$ curl -sL https://dr-hubchallenges.s3.us-west-2.amazonaws.com/Crypto/F4c70r5_Challenge.rar -o th3factor.rar

┌──(zham㉿kali)-[~/Downloads]
└─$ 7z x th3factor.rar -oth3factor_ext -y
7-Zip 26.02 ...
Extracting archive: th3factor.rar
Everything is Ok
Files: 2
Size:       5228
Compressed: 2930
```

`7zr.exe` (the standalone extractor) does not support RAR5, so use the full 7-Zip if you are on Windows. On Kali, `unrar x th3factor.rar` is enough.

### Step 2: Read the source and the output

```text
┌──(zham㉿kali)-[~/Downloads]
└─$ cat th3factor_ext/chall.py
from Crypto.Util.number import *
import gmpy2
from flag import secret
p = getPrime(4096)
tmp = p + 1
while True:
    if gmpy2.is_prime(tmp):
        q = tmp
        break
    tmp += 1

n = p*q
e = 65537
print('n =', n)
print('e =', e)
enc = pow(bytes_to_long(secret.encode('utf-8')), e, n)
print('c =', enc)
```

`output.txt` contains the three integers `n`, `e = 65537`, and `c` we need to crack.

### Step 3: Fermat-factor the modulus

Fermat's method, in three lines of math, plus the loop:

```python
from gmpy2 import isqrt, is_square

a = isqrt(n)
if a * a < n:
    a += 1
while True:
    b2 = a * a - n
    if is_square(b2):
        b = isqrt(b2)
        p = int(a - b)
        q = int(a + b)
        break
    a += 1
```

The size of `a` in 4096-bit RSA is roughly half the modulus in bits. Each iteration increments `a` by 1 and checks `a^2 - n`. With `q - p` tiny, the loop closes in a handful of steps. In our case, zero iterations.

### Step 4: Decrypt

Once we have `p` and `q`, standard RSA decryption:

```python
phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)
m = pow(c, d, n)
flag = long_to_bytes(m)
```

### Step 5: Run it

```python
from gmpy2 import isqrt, is_square
from Crypto.Util.number import long_to_bytes

n = 951752236915140832199748908693039643482784483902074328805152520574468385894787697421628889837312458972368822789183098930476868578994142902453764619470382186354755124562803268913310858946286402116516483754756602529140275651078834300546643264985329750684825417442514923821552633128625753457645015075044061956724052192812576201789794767301565010564202298988374151879060406294779207920467185412840082028372405791915383934456951737197975581056577455791036472946853658594411665332114506312107092278569171428558469601903172523050878720198012321065470355433469102888390983859620558787782721021089046454177636243251008530778652539935319177019860166186598073853688108173567866856964231247743467203884294661799001344528347401880203635793885635687603373996944778461477934238349308758143858756378007109795423094162767268604861217986574048575615695036605182467246663712698158708360994071228569740025875000061607591055998995791318294626029902423257925493557973396873086155141354215324268519945474274624518403980430243297107310646831850667409915421977427982814772841812364106728134725959018907476291114992862954747327639913039819011123510523468215933213307149052291041234690528992120953812506086775432947875150929032507470872383342321761152185862410954914695269256060010182103092293436220392161939322643220150850208969833274937053068973036583300776912495875448942037637954685467830888130579233843151020956996407127776535323875659902175256183919651900586231557101839033051692618183938054400883059654179603789649279342156436311107337135650837932570003864094755382785765132441275390932663926677067406875136312313026192349567835315882590179528261212886474357396988032402033951840198822593311717170345608440901322529031100463858003133206628129764268267186114478751138267868108177825787340514421124393463100710365602111990713166880105539662820515965997510336916057089919924127382268740016570933153882739481179823220194457498711735966237458544092166854492151855733680113669882834970917588467468450763773336882979228362194182442258322316805501041863297777969310334720546258597111615461312729100390612277069296070632654079517272872979055722183223194776869479328497670120352467722367536755524499589657444808423490113499222992115969009472046264319634133903375127278919109319803759184078586322967338305943072778915505052846361177654906506357532514407981608861738428484545619373078305491281976784140033166189850676357295084311575339612481840333505348160169849713312838754559337662281366047808411
e = 65537
c = 327077386348346101184096522158226652435706099109225871900230605984351117903800246594337858410998149918232043480026957704607340241003909393490401385485967743182982413825006847930414171836365770142856359887366316596069720587979267537855809519478307478497476670378851336046128690581039298872182315778241635987972130791221393116202794711834897336580404069432555731332417554769920971759422836093644474913072748419219775921177794703183463315887088800152508124613335592138959844405427877616162481782552685977904222219470836883362427047811047129537868670830271572458177982888737218480600629620866088954699453114643847442370426675902077649948684148966904979971879186350657529867576919878719798381783529320030879788710833303137705581868186648545623094120792531304439317096445770907381060231469831880099129024887979180049500212268418241730570329522546476427136143317324249361548308164803903878761206743509441852708440542456223079124860276831333647047599740892333186355672896520911048217823236552892724847829949668610259009435097223596719104078489761546715092840149323895747624504395584601579144904792920541825749864659143193662609460918063314733238927359300548944228296908818325053348886598442688500795391716150621274601216681553976683866131173458417009219427716408782474282016150081936949011159232183305456506255260128017517283847723434446687211648945191738498243855399126444288977984419400412388096293382856052759009813224850897743317819017365421420567063206322176282003030630564379588629232090789463210087919793870744942378934994203557879067720951637556039454580251080480853408218836150626461790953446312776137924265253529859339253679904558759148971395984135661351771162122128182000249840629158929879588788517248104174638728121624277244803476490932860470492654810980915069811506536290083966326945180552995137541908382419642851304697704419620393233170013467112815287659902036962453676681004661436019063891097253794023633083935593859211244178961282904838164034035503609018017085207813372743755106523870407300139090930471246246452348347608751309929620939053506778225492876252594499312034372725757786558330299216112395531067775533238799121023265242763734573994957531160562422049356773668682449519855511601566261028308457741280980377600910658293342522613412979271358590917850339008659636307394967716472776596347614221668364785104488251632443992650239493772549442105328396648365818985242371694074768517093063734552089273679040641390304309114286021181293539442153357310326761928632

a = isqrt(n)
if a * a < n:
    a += 1
for i in range(1_000_000):
    b2 = a * a - n
    if is_square(b2):
        b = isqrt(b2)
        p = int(a - b)
        q = int(a + b)
        print(f"[+] factored after {i} iterations")
        break
    a += 1

assert p * q == n
phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)
m = pow(c, d, n)
print(long_to_bytes(m))
```

```text
┌──(zham㉿kali)-[~/Downloads]
└─$ python th3factor_solve.py
[+] factored after 0 iterations
[+] flag = b'flag{H0p3_Y0u_3nj0y3d_y0ur_f4ct0r1z4t10n}'
```

### Step 6: Submit

Paste `flag{H0p3_Y0u_3nj0y3d_y0ur_f4ct0r1z4t10n}` into the Answer box. The page goes green.

## What Happened Internally

| Stage              | What it does                                                                  | Result                                          |
|--------------------|-------------------------------------------------------------------------------|-------------------------------------------------|
| Read `chall.py`    | Spotted that `q` is the first prime after `p`, so `q - p` is tiny              | Identified Fermat attack                        |
| Run Fermat         | Walk `a` from `isqrt(n)` upward, check whether `a^2 - n` is a square          | `p` and `q` found                               |
| Decrypt RSA        | `d = e^-1 mod (p-1)(q-1)`, `m = c^d mod n`, then `long_to_bytes(m)`           | ASCII flag text                                 |
| Submit             | Paste into the Answer box                                                     | Challenge accepted                              |

## Alternative Solve Methods

### Alternative 1: SymPy or pure-Python Fermat

If `gmpy2` is not installed, you can implement Fermat with the standard `math.isqrt` from Python 3.8+. It is slower because Python big integers lack the GMP fast path, but still completes in seconds for a 4096-bit modulus when `k` is small.

```python
import math

def is_square(n):
    if n < 0:
        return False
    r = math.isqrt(n)
    return r * r == n

a = math.isqrt(n)
if a * a < n:
    a += 1
for _ in range(1_000_000):
    b2 = a * a - n
    if is_square(b2):
        b = math.isqrt(b2)
        p = a - b
        q = a + b
        break
    a += 1
```

### Alternative 2: Fermat via `sage`

Sage ships `factor(n)`, which tries Fermat automatically for close primes.

```text
sage: factor(n)
```

This is a one-liner on systems with Sage installed (most CTF Kali setups have it). It may try Pollard rho or ECM first; if those fail, it falls back to Fermat. Either way, it is slow because Sage does not know the primes are close. The Python Fermat loop is faster here.

### Alternative 3: msieve or yafu

For real-world close-prime RSA, dedicated sievers like `msieve` or `yafu` are state of the art. They run the Fermat loop in low-level C and finish the same 4096-bit example in milliseconds. Both are pre-installed on Kali.

```text
┌──(zham㉿kali)-[~/Downloads]
└─$ msieve -e 8192 -q
# or
┌──(zham㉿kali)-[~/Downloads]
└─$ yafu "factor(n)"
```

Either prints `p` and `q` directly. They are overkill for this challenge but worth knowing for harder variants.

## Tools Used

| Tool             | Purpose                                                                  |
|------------------|--------------------------------------------------------------------------|
| curl             | Download the challenge archive                                           |
| 7-Zip / unrar    | Extract the RAR archive                                                  |
| Python 3         | Implement Fermat's factorization and standard RSA decryption             |
| gmpy2            | Fast `isqrt` and `is_square` over big integers                          |
| PyCryptodome     | `long_to_bytes` to convert the plaintext integer back to a string       |

## Key Takeaways

- A 4096-bit RSA modulus is not automatically secure. If `p` and `q` are close, Fermat's method factors `n` in `O(k)` steps where `k = q - p`.
- A safe RSA key generation routine must ensure `q - p` is large. The standard rule of thumb is `q - p > 2^(n/2 - 100)` for an `n`-bit modulus.
- Consecutive primes near a large random number are typically only a few hundred apart, so the naive "first prime after p" construction in `chall.py` produces trivially weak keys.
- The flag content `H0p3_Y0u_3nj0y3d_y0ur_f4ct0r1z4t10n` reads as "hope you enjoyed your factorization", a wink from the challenge author that Fermat was the intended route.
