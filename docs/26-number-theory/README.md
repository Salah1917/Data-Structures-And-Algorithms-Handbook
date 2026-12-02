# Number Theory

> **Lesson 26 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — Number theory powers a huge slice of DSA: the Sieve of
> Eratosthenes finds all primes up to `n` in `O(n log log n)`, GCD/LCM and fast
> exponentiation run in `O(log n)`, and prime factorization unlocks divisors,
> digits, and more. Master these primitives and many "hard" problems collapse
> to a few lines.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Prime Numbers](#2-prime-numbers)
- [3. GCD and LCM](#3-gcd-and-lcm)
- [4. Exponentiation](#4-exponentiation)
- [5. Geometry Essentials](#5-geometry-essentials)
- [6. Implementation (C++)](#6-implementation-c)
- [7. Complexity Analysis](#7-complexity-analysis)

---

## 1. Intuition

Most DSA problems are about *structure* — arrays, trees, graphs. A stubborn
minority are about *numbers*: "is `n` prime?", "how many ways can you climb
stairs?", "compute `a^b mod m`", "does point `C` lie left of `AB`?". These look
unrelated but share two hidden themes:

- **Everything is division with a remainder.** The remainder operator `%` is the
  workhorse behind GCD, hashing, cyclic indexing, and digit extraction.
- **Grow the exponent, not the count.** Algorithms like binary exponentiation and
  Euclid's algorithm shrink the problem **by half each step**, so they run in
  logarithmic time even for numbers near `10^18`.

Think of modular arithmetic like a clock. On a 12-hour clock, `10 + 5 = 3`, not
`15`. We only ever keep the remainder. That single idea prevents overflow, makes
hash codes fit in a bucket, and lets us count astronomically large answers by
reporting them modulo `10^9 + 7`.

> [!NOTE]
> Competitive programming and interviews reuse a small set of constants:
> `MOD = 1e9 + 7` (prime, fits in 32 bits, `2` is a primitive root) and sometimes
> `1e9 + 9` or `998244353`. Prime moduli let us **divide** via modular inverses.

The clock analogy is the doorway to modular arithmetic; the next lesson,
[Lesson 27 — Combinatorics & Modular Arithmetic](../27-combinatorics-and-modular-arithmetic/README.md),
dives into remainders, inverses, and counting. This lesson builds the
number-theory half of the toolkit: primes, GCD/LCM, factorization, and fast
exponentiation.

## 2. Prime Numbers

A **prime** is an integer `> 1` with exactly two divisors: `1` and itself.
Anything else `> 1` is **composite**.

### 2.1 Primality by trial division

If `n = a·b` with `a ≤ b`, then `a ≤ √n`. So it suffices to test divisors up to
`√n` — any composite has a factor at or below the square root.

```text
isPrime(n):
  if n < 2: return false
  for d in 2 .. floor(sqrt(n)):
     if n % d == 0: return false
  return true
```

This is `O(√n)` — fine for a single `n`, hopeless for "find all primes ≤ 10⁶".

### 2.2 Sieve of Eratosthenes

To find **all** primes up to `n`, mark composites instead of testing each number:

1. Assume every number `2..n` is prime.
2. Start at `p = 2`. If `p` is still unmarked, mark all multiples `p², p²+p, …` as composite.
3. Stop when `p·p > n`; everything still unmarked is prime.

```mermaid
flowchart TD
    S["Start: 2..n all assumed prime"] --> P2["p = 2: mark 4, 6, 8, 10, ..."]
    P2 --> P3["p = 3: mark 6, 9, 12, ..."]
    P3 --> P4["p = 4: already marked -> skip"]
    P4 --> P5["p = 5: mark 10, 15, 20, ..."]
    P5 --> P6["stop when p * p > n"]
    P6 --> R["Unmarked numbers are prime"]
```

*Figure 1 — The sieve marks each prime's multiples once.*

Starting inner marking at `p²` (not `2p`) is the standard optimization: smaller
multiples were already marked by smaller primes.

### 2.3 Segmented sieve (brief)

For huge `n` (say `10¹²`) with a small interval `[L, R]`, the full boolean array is
too big. A **segmented sieve** keeps only a small block `[L, R]`, uses the primes
up to `√R` (found by a normal sieve), and marks composites inside the block. Its
total cost is about `O((R − L + 1) log log R + √R)`.

### 2.4 Prime factorization and number of divisors

Trial-divide up to `√n`; whatever remains `> 1` is a prime factor:

```text
factorize(n):
  factors = []
  for d in 2 .. floor(sqrt(n)):
     while n % d == 0: factors.push(d); n /= d
  if n > 1: factors.push(n)
  return factors
```

Writing `n = p₁^{e₁} · p₂^{e₂} · …`, the **number of divisors** is:

```text
d(n) = (e₁ + 1)(e₂ + 1)…(eₖ + 1)
```

because each exponent can independently range from `0` to `eᵢ`.

## 3. GCD and LCM

The **greatest common divisor** `gcd(a, b)` is the largest integer dividing both.
The **least common multiple** `lcm(a, b)` is the smallest positive integer that
both divide.

### 3.1 Euclid's algorithm

Repeatedly replace `(a, b)` with `(b, a mod b)` until the second value is `0`.
The first value is the GCD.

```mermaid
flowchart TD
    A["gcd(48, 36)"] --> B["48 mod 36 = 12 -> gcd(36, 12)"]
    B --> C["36 mod 12 = 0 -> gcd(12, 0)"]
    C --> D["b = 0, so answer = 12"]
```

*Figure 2 — Euclid's algorithm on `gcd(48, 36)` finishes in two steps.*

Why it works: any common divisor of `a` and `b` also divides `a mod b`, so the
common-divisor set never changes — only the numbers shrink.

### 3.2 lcm via gcd

Never compute `a * b / gcd(a, b)` directly (it can overflow). Divide first:

```text
lcm(a, b) = a / gcd(a, b) * b
```

### 3.3 Extended Euclid and Bézout's identity

**Bézout's identity** says integers `x, y` exist with:

```text
a·x + b·y = gcd(a, b)
```

The **extended Euclid** algorithm computes `gcd` *and* a valid `(x, y)` by
unwinding the recursion. It is the key to modular inverses when the modulus is
not prime — the full modular-inverse story is in
[Lesson 27](../27-combinatorics-and-modular-arithmetic/README.md).

## 4. Exponentiation

### 4.1 Fast (binary) exponentiation

Computing `aⁿ` naively costs `n` multiplications. Instead, use
`aⁿ = (a^{n/2})²` and only multiply the base in when the current bit is `1`.
This is `O(log n)` multiplications.

```mermaid
flowchart LR
    B1["base = 3 = 3^1"] --> B2["base = 9 = 3^2"]
    B2 --> B4["base = 81 = 3^4"]
    B4 --> B8["base = 6561 = 3^8"]
    B1 -. "bit 0 set" .-> R["result *= 3^1"]
    B4 -. "bit 2 set" .-> R
    B8 -. "bit 3 set" .-> R
    R --> ANS["result = 3 * 3^4 * 3^8 = 3^13"]
```

*Figure 3 — `3^13` from squarings; `13 = 1101₂` selects bits 0, 2, 3.*

Because `13 = 8 + 4 + 1`, we only need the squarings `3¹, 3⁴, 3⁸`. Fold the
modulus into every multiplication to keep values bounded → **`pow mod`**.

### 4.2 Matrix exponentiation (teaser)

Replace the base with a matrix and the same squaring trick computes linear
recurrences in `O(k³ log n)` for a `k×k` matrix. The classic:

```text
[ F(n+1) ]   [ 1 1 ]ⁿ   [ F(1) ]
[ F(n)   ] = [ 1 0 ]  · [ F(0) ]
```

so the `n`-th Fibonacci number takes `O(log n)` matrix multiplies instead of `O(n)`.

The modular half of exponentiation — dividing under a modulus via the
**modular inverse** — is covered next in
[Lesson 27](../27-combinatorics-and-modular-arithmetic/README.md).

## 5. Geometry Essentials

Only a few geometric primitives appear in DSA problems, and they are all integer
arithmetic.

### 5.1 Squared distance

Avoid floating point until the end; compare **squared** distances:

```text
dist²(A, B) = (Ax - Bx)² + (Ay - By)²
```

### 5.2 Cross product and orientation

For vectors `AB` and `AC`, the 2D cross product `AB × AC` is a scalar:

```text
cross = (Bx - Ax)(Cy - Ay) - (By - Ay)(Cx - Ax)
```

Its **sign** tells you the turn direction: `> 0` left turn (counter-clockwise),
`< 0` right turn (clockwise), `= 0` collinear.

```mermaid
flowchart TD
    P["cross = AB x AC"] --> Z{"sign?"}
    Z -->|"positive"| L["C is left of AB (CCW)"]
    Z -->|"negative"| R["C is right of AB (CW)"]
    Z -->|"zero"| C["C, A, B are collinear"]
```

*Figure 4 — The cross-product sign classifies orientation.*

### 5.3 Polygon area (shoelace)

For a simple polygon with vertices `(x₀,y₀) … (xₙ₋₁,yₙ₋₁)`:

```text
2·Area = |Σ (xᵢ·yᵢ₊₁ − xᵢ₊₁·yᵢ)|     (indices wrap around)
```

## 6. Implementation (C++)

A complete, compilable C++17 program with GCD, sieve, fast `pow mod`, `nCr`, and
two modular-inverse routines, plus a `main()` demo. Standard library only. The
modular-inverse and nCr pieces are explained in
[Lesson 27](../27-combinatorics-and-modular-arithmetic/README.md); they appear
here so the program stays whole.

```cpp
#include <iostream>
#include <vector>

using int64 = long long;
const int64 MOD = 1000000007LL;  // 1e9 + 7, a prime

// ---------- GCD / LCM ----------
// Euclid, iterative: O(log min(a, b)).
int64 gcdIter(int64 a, int64 b) {
    while (b != 0) {
        int64 t = a % b;
        a = b;
        b = t;
    }
    return a;
}

// Same idea, recursive.
int64 gcdRec(int64 a, int64 b) {
    return b == 0 ? a : gcdRec(b, a % b);
}

// Divide before multiplying to avoid overflow.
int64 lcm(int64 a, int64 b) {
    return a / gcdIter(a, b) * b;
}

// ---------- Extended Euclid ----------
// Returns gcd(a, b) and sets x, y with a*x + b*y = gcd(a, b).
int64 extgcd(int64 a, int64 b, int64& x, int64& y) {
    if (b == 0) {
        x = 1;
        y = 0;
        return a;
    }
    int64 x1, y1;
    int64 g = extgcd(b, a % b, x1, y1);
    x = y1;
    y = x1 - (a / b) * y1;
    return g;
}

// ---------- Fast exponentiation (mod) ----------
// Computes base^exp mod mod in O(log exp).
// __int128 is a GCC/Clang extension that avoids 64-bit overflow on the
// intermediate product when mod is close to 2^63.
int64 powMod(int64 base, int64 exp, int64 mod) {
    base %= mod;
    if (base < 0) base += mod;
    int64 result = 1 % mod;
    while (exp > 0) {
        if (exp & 1LL) result = (__int128)result * base % mod;
        base = (__int128)base * base % mod;
        exp >>= 1;
    }
    return result;
}

// ---------- Modular inverse ----------
// Fermat: valid only when mod is prime and a is not a multiple of mod.
int64 modInversePrime(int64 a, int64 mod) {
    return powMod(a, mod - 2, mod);
}

// Extended Euclid: valid for any mod with gcd(a, mod) == 1.
// Returns -1 if no inverse exists.
int64 modInverse(int64 a, int64 mod) {
    int64 x, y;
    int64 g = extgcd(a, mod, x, y);
    if (g != 1) return -1;
    return (x % mod + mod) % mod;
}

// ---------- Sieve of Eratosthenes ----------
// isPrime[i] == true iff i is prime, for 0 <= i <= n. O(n log log n).
std::vector<bool> sieve(int n) {
    std::vector<bool> isPrime(n + 1, true);
    if (n >= 0) isPrime[0] = false;
    if (n >= 1) isPrime[1] = false;
    for (int64 i = 2; i * i <= n; ++i) {
        if (isPrime[i]) {
            for (int64 j = i * i; j <= n; j += i) isPrime[j] = false;
        }
    }
    return isPrime;
}

// ---------- Prime factorization ----------
std::vector<int64> factorize(int64 n) {
    std::vector<int64> factors;
    for (int64 d = 2; d * d <= n; ++d) {
        while (n % d == 0) {
            factors.push_back(d);
            n /= d;
        }
    }
    if (n > 1) factors.push_back(n);
    return factors;
}

// Number of divisors from a factorization, via the (e_i + 1) product.
int64 numDivisors(int64 n) {
    int64 count = 1;
    for (int64 d = 2; d * d <= n; ++d) {
        if (n % d == 0) {
            int64 e = 0;
            while (n % d == 0) { n /= d; ++e; }
            count *= (e + 1);
        }
    }
    if (n > 1) count *= 2;  // leftover prime with exponent 1
    return count;
}

// ---------- Factorials / nCr mod p ----------
std::vector<int64> fact, invFact;

// Precompute 0!..n! and their inverses mod a PRIME p (requires n < p).
void initFactorials(int n, int64 mod) {
    fact.assign(n + 1, 1);
    invFact.assign(n + 1, 1);
    for (int i = 1; i <= n; ++i) fact[i] = fact[i - 1] * i % mod;
    invFact[n] = modInversePrime(fact[n], mod);
    for (int i = n; i >= 1; --i) invFact[i - 1] = invFact[i] * i % mod;
}

// n choose r, modulo a prime p. O(1) after preprocessing.
int64 nCr(int n, int r, int64 mod) {
    if (r < 0 || r > n) return 0;
    return fact[n] * invFact[r] % mod * invFact[n - r] % mod;
}

int main() {
    std::cout << "gcd(48, 36)      = " << gcdIter(48, 36) << '\n';
    std::cout << "lcm(4, 6)        = " << lcm(4, 6) << '\n';
    std::cout << "2^10 mod 1000    = " << powMod(2, 10, 1000) << '\n';
    std::cout << "3^13 mod 1e9+7   = " << powMod(3, 13, MOD) << '\n';

    auto isPrime = sieve(30);
    std::cout << "primes <= 30     : ";
    for (int i = 2; i <= 30; ++i) if (isPrime[i]) std::cout << i << ' ';
    std::cout << '\n';

    std::cout << "divisors(36)     = " << numDivisors(36) << '\n';
    std::cout << "inverse(3, 11)   = " << modInverse(3, 11) << '\n';
    std::cout << "inverse(6, 9)    = " << modInverse(6, 9) << " (-1 = none)\n";

    initFactorials(20, MOD);
    std::cout << "C(20, 5) mod p   = " << nCr(20, 5, MOD) << '\n';
    return 0;
}
```

A brief C# counterpart using `BigInteger` for large exact math:

```csharp
using System;
using System.Numerics;

static long Gcd(long a, long b) => b == 0 ? a : Gcd(b, a % b);

// Modular exponentiation with 64-bit-safe reduction.
static long PowMod(long b, long e, long m) {
    long r = 1 % m;
    b %= m;
    while (e > 0) {
        if ((e & 1) == 1) r = (long)((Int128)r * b % m);
        b = (long)((Int128)b * b % m);
        e >>= 1;
    }
    return r;
}

// .NET offers exact math via BigInteger when overflow is unacceptable.
BigInteger huge = BigInteger.Pow(2, 100);
Console.WriteLine(Gcd(48, 36));          // 12
Console.WriteLine(PowMod(3, 13, 1_000_000_007));
```

## 7. Complexity Analysis

| Algorithm | Time | Space | Notes |
|-----------|------|-------|-------|
| Trial-division primality (one `n`) | O(√n) | O(1) | Test up to `⌊√n⌋` |
| Sieve of Eratosthenes | O(n log log n) | O(n) | Marking starts at `p²` |
| Segmented sieve `[L, R]` | O((R−L) log log R + √R) | O(R−L) | Small memory footprint |
| Prime factorization (trial division) | O(√n) | O(log n) | Worst case prime `n` |
| Number of divisors | O(√n) | O(1) | Reuses factorization loop |
| Euclid GCD (iterative/recursive) | O(log min(a,b)) | O(1) / O(log) | Halving each step |
| Extended Euclid | O(log min(a,b)) | O(log) | Recursion depth |
| Fast exponentiation `aⁿ` | O(log n) | O(1) | One multiply per set bit |
| `pow mod` | O(log n) | O(1) | Reduce every product |
| Fermat inverse `a^{p-2}` | O(log p) | O(1) | Prime modulus, `a ⊄ p` |
| Extended-Euclid inverse | O(log m) | O(log) | Any coprime modulus |
| Pascal's triangle to row `n` | O(n²) | O(n) | Rolling row |
| nCr with factorials mod `p` | O(n) preprocess, O(1) query | O(n) | Requires prime `p`, `n < p` |
| Matrix exponentiation (`k×k`) | O(k³ log n) | O(k²) | Fibonacci `k = 2` → O(log n) |
| Cross-product orientation | O(1) | O(1) | Integer arithmetic |
| Shoelace polygon area | O(n) | O(1) | `n` vertices |

The `log` in GCD and fast exponentiation is the same phenomenon as binary search:
each iteration roughly halves the remaining "size" (the second argument, or the
exponent).

---

> **Next:** [Practice — Number Theory](practice.md)
