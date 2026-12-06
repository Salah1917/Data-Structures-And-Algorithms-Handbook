# Combinatorics & Modular Arithmetic — Practice

> **Lesson 27 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [1. Warm-up Questions](#1-warm-up-questions)
- [2. Guided Exercises](#2-guided-exercises)
- [3. Practice Problems](#3-practice-problems)
- [4. Complexity Review](#4-complexity-review)
- [5. Common Mistakes](#5-common-mistakes)
- [6. Key Takeaways](#6-key-takeaways)
- [7. Further Reading](#7-further-reading)

---

## 1. Warm-up Questions

- **Q.** When does a modular inverse exist?
  **A.** Exactly when `gcd(a, m) = 1`. Otherwise `a` is a zero divisor mod `m` and no inverse exists.
- **Q.** How do you compute `C(n, r) mod p` for large `n`?
  **A.** Precompute factorials and inverse factorials mod `p` (`O(n)`), then `O(1)` per query — valid for prime `p` with `n < p`. Use Lucas' theorem for `n ≥ p`.

## 2. Guided Exercises

### Example 1 — `nCr mod p` using modular inverses

1. **Problem:** Compute `C(n, r) mod p` for many queries, with `p = 10^9 + 7`
   prime and `n` up to `10^6`.
2. **Intuition:** Factor-ials are huge, but `C(n, r) = n! / (r!(n−r)!)`. Under a
   prime modulus, division becomes multiplication by an inverse computed with
   Fermat's little theorem.
3. **Approach:** Precompute `fact[i] = i! mod p`. Compute `invFact[n]` once as
   `fact[n]^{p−2}`, then walk *down* to fill every `invFact[i]`. Each query is then
   three multiplications.
4. **Solution:**
   ```cpp
   #include <vector>
   using int64 = long long;
   const int64 MOD = 1000000007LL;

   std::vector<int64> fact, invFact;

   int64 powMod(int64 base, int64 exp, int64 mod) {
       int64 result = 1 % mod;
       base %= mod;
       while (exp > 0) {
           if (exp & 1LL) result = (__int128)result * base % mod;
           base = (__int128)base * base % mod;
           exp >>= 1;
       }
       return result;
   }

   void init(int n) {
       fact.assign(n + 1, 1);
       invFact.assign(n + 1, 1);
       for (int i = 1; i <= n; ++i) fact[i] = fact[i - 1] * i % MOD;
       invFact[n] = powMod(fact[n], MOD - 2, MOD);      // Fermat inverse
       for (int i = n; i >= 1; --i) invFact[i - 1] = invFact[i] * i % MOD;
   }

   int64 nCr(int n, int r) {
       if (r < 0 || r > n) return 0;
       return fact[n] * invFact[r] % MOD * invFact[n - r] % MOD;
   }
   ```
5. **Complexity:** `O(n)` preprocessing, `O(1)` per query, `O(n)` space.
6. **Edge cases:** Requires `p` prime and `n < p`; otherwise `fact[n] ≡ 0` and the
   inverse is meaningless (use Lucas' theorem when `n ≥ p`). `r < 0` or `r > n`
   returns `0` by convention.

## 3. Practice Problems

The full math problem set for Lessons 26–27. The number-theory rows (1–5, 10,
11) pair with [Lesson 26's practice](../26-number-theory/practice.md); the rest
are this lesson's focus.

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Count Primes (`n` primes below `n`) | Easy | Sieve of Eratosthenes |
| 2 | Pow(x, n) — fast power | Medium | Binary exponentiation |
| 3 | Compute `a^b mod m` for huge `b` | Medium | `pow mod` + overflow |
| 4 | Number of divisors of `n` | Easy | Prime factorization |
| 5 | GCD of an array / LCM of an array | Easy | Euclid, overflow-safe LCM |
| 6 | Modular inverse of `a` mod `m` | Medium | Fermat / extended Euclid |
| 7 | Binomial coefficient `nCr mod p` | Medium | Factorials + inverse factorials |
| 8 | Unique Binary Search Trees (Catalan) | Medium | Catalan numbers |
| 9 | Distribute candies into bins (stars and bars) | Medium | Combinations |
| 10 | Fibonacci in `O(log n)` | Hard | Matrix exponentiation |
| 11 | Count lattice points / polygon area | Hard | Cross product, shoelace |
| 12 | Solve `x ≡ a (mod m)` systems (CRT intro) | Hard | Extended Euclid |

## 4. Complexity Review

| Operation | Time | Space |
|-----------|------|-------|
| Primality test (trial division) | O(√n) | O(1) |
| Sieve of Eratosthenes | O(n log log n) | O(n) |
| Prime factorization | O(√n) | O(log n) |
| Number of divisors | O(√n) | O(1) |
| Euclid GCD | O(log min(a,b)) | O(1) |
| Extended Euclid | O(log min(a,b)) | O(log) |
| Fast exponentiation | O(log n) | O(1) |
| `pow mod` | O(log n) | O(1) |
| Modular inverse (Fermat) | O(log m) | O(1) |
| Modular inverse (ext. Euclid) | O(log m) | O(log) |
| nCr via factorials mod `p` | O(n) prep / O(1) query | O(n) |
| Pascal's triangle row `n` | O(n²) | O(n) |
| Matrix exponentiation `k×k` | O(k³ log n) | O(k²) |
| Orientation (cross product) | O(1) | O(1) |
| Polygon area (shoelace) | O(n) | O(1) |

## 5. Common Mistakes

> [!WARNING]
> **Integer overflow in multiplication.** `(a * b) % m` with `a, b` near `10^9`
> overflows 32-bit `int`, and near `10^18` overflows 64-bit `long long`. Use
> `long long` everywhere, or cast to `__int128` before multiplying under a large
> modulus. Reduce operands *before* the multiply, not after.

> [!WARNING]
> **Dividing under a modulus.** `(a / b) % m` is wrong. Division mod `m` means
> multiplying by `b^{-1} mod m`, which exists only when `gcd(b, m) = 1`. If they
> share a factor, there is no inverse and you must factor or use a different
> approach.

> [!WARNING]
> **Using Fermat's inverse on a composite modulus.** `a^{m-2}` is the inverse only
> when `m` is prime. With composite `m`, use extended Euclid and return `-1` when
> `gcd(a, m) ≠ 1`.

> [!WARNING]
> **Negative remainders.** In C++, `%` can return a negative value. Normalize with
> `((x % m) + m) % m` before using a remainder as an index or a modular result.

## 6. Key Takeaways

- `%` and integer division are the backbone of number theory in code.
- Under a modulus you may `+`, `−`, `*` freely — but never divide; multiply by an inverse.
- Euclid's algorithm and binary exponentiation both run in `O(log n)` because they halve the problem each step.
- A modular inverse exists iff `gcd(a, m) = 1`; use Fermat for prime `m`, extended Euclid otherwise.
- The Sieve of Eratosthenes finds all primes up to `n` in `O(n log log n)`; start at `p²`.
- Combinatorics is factorial bookkeeping: precompute `fact` and `invFact` mod a prime for `O(1)` nCr.
- Use `long long` (and `__int128` for products) to defeat overflow; reduce operands before multiplying.
- Small geometry (squared distance, cross product, shoelace) is integer arithmetic — no floating point needed.

## 7. Further Reading

- [cp-algorithms.com — Algebra](https://cp-algorithms.com/algebra/) — Euclid, extended Euclid, CRT, modular arithmetic.
- [cp-algorithms.com — Sieve of Eratosthenes](https://cp-algorithms.com/algebra/sieve-of-eratosthenes.html) — full sieve and segmented variant.
- [cp-algorithms.com — Binary Exponentiation](https://cp-algorithms.com/algebra/binary-exp.html) — fast power and matrix exponentiation.
- [cp-algorithms.com — Modular Inverse](https://cp-algorithms.com/algebra/module-inverse.html) — existence conditions and algorithms.
- [Wikipedia — Modular arithmetic](https://en.wikipedia.org/wiki/Modular_arithmetic)
- [Wikipedia — Euclidean algorithm](https://en.wikipedia.org/wiki/Euclidean_algorithm)
- [Wikipedia — Sieve of Eratosthenes](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes)
- [Wikipedia — Binomial coefficient](https://en.wikipedia.org/wiki/Binomial_coefficient)
- [Wikipedia — Catalan number](https://en.wikipedia.org/wiki/Catalan_number)
- CLRS, *Introduction to Algorithms*, Chapter 31 (Number-Theoretic Algorithms).

See also: [Complexity Analysis](../02-complexity-analysis/README.md) and
[Bit Manipulation](../25-bit-manipulation/README.md).

---

> **Next:** [Lesson 28 — The Interview Framework](../28-interview-framework/README.md)
