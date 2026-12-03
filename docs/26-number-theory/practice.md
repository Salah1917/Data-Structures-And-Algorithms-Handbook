# Number Theory — Practice

> **Lesson 26 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [1. Warm-up Questions](#1-warm-up-questions)
- [2. Guided Exercises](#2-guided-exercises)
- [3. Practice Problems](#3-practice-problems)
- [4. Complexity Review](#4-complexity-review)
- [5. Common Mistakes](#5-common-mistakes)
- [6. Key Takeaways](#6-key-takeaways)

---

## 1. Warm-up Questions

Answer these out loud before touching the keyboard — they map directly to the
explanation day.

- **Q.** Why does Euclid's algorithm terminate so quickly?
  **A.** Each step replaces `(a, b)` with `(b, a mod b)`, and `a mod b < b/2`
  whenever `b > 0` (or `< b` otherwise), so the pair shrinks geometrically — `O(log min(a,b))` steps.
- **Q.** Why prefer `a / gcd(a,b) * b` over `a * b / gcd(a,b)` for LCM?
  **A.** The second form can overflow before the division; dividing first keeps the intermediate product small.
- **Q.** How many divisors does `n` have?
  **A.** From `n = ∏ pᵢ^{eᵢ}`, it is `∏ (eᵢ + 1)`.
- **Q.** How do you find all primes up to `10^7` quickly?
  **A.** Sieve of Eratosthenes in `O(n log log n)`; start marking at `p²`.

## 2. Guided Exercises

Work each example end to end: restate the problem, hand-run a small case, then
trace the solution code line by line.

### Example 1 — Count primes below `n` (Sieve)

1. **Problem:** Given `n`, return the number of primes strictly less than `n`
   (e.g. `n = 10` → `4`, the primes `2, 3, 5, 7`).
2. **Intuition:** Testing each number for primality is too slow. Mark composites
   in bulk so unmarked numbers are prime.
3. **Approach:** Run the Sieve of Eratosthenes up to `n − 1`, then count `true`
   entries. Start marking at `i·i` and stop at `i·i < n`.
4. **Solution:**
   ```cpp
   #include <vector>

   int countPrimes(int n) {
       if (n < 3) return 0;
       std::vector<bool> isPrime(n, true);  // indices 0 .. n-1
       isPrime[0] = isPrime[1] = false;
       for (long long i = 2; i * i < n; ++i) {
           if (!isPrime[i]) continue;
           for (long long j = i * i; j < n; j += i) isPrime[j] = false;
       }
       int count = 0;
       for (int i = 2; i < n; ++i) if (isPrime[i]) ++count;
       return count;
   }
   ```
5. **Complexity:** `O(n log log n)` time, `O(n)` space.
6. **Edge cases:** `n ≤ 2` → `0`; guard `i * i` with `long long` (or check
   `i <= n / i`) so the loop bound cannot overflow for large `n`.

### Example 2 — Fast exponentiation modulo `p`

1. **Problem:** Compute `aᵇ mod p` where `a` and `b` can be up to `10^18`
   (e.g. `pow(2, 10, 1000) = 24`).
2. **Intuition:** Do `b` multiplications is far too slow. Square the base and peel
   off binary digits of `b` instead.
3. **Approach:** While `b > 0`: if the lowest bit of `b` is set, multiply
   `result` by the current base; then square the base and shift `b` right. Reduce
   modulo `p` after every multiplication.
4. **Solution:**
   ```cpp
   using int64 = long long;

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
   ```
5. **Complexity:** `O(log b)` time, `O(1)` space.
6. **Edge cases:** `mod == 1` → answer `0` (handled by `1 % mod`); negative base
   is normalized; when `mod` may exceed `2³¹`, cast products to `__int128` (GCC)
   or reduce via a manual multiply to avoid 64-bit overflow.

### Example 3 — GCD and LCM of an array

1. **Problem:** For an array `a`, compute `gcd` and `lcm` of all elements
   (careful with overflow).
2. **Intuition:** Both operations are associative, so fold across the array:
   `gcd(a, b, c) = gcd(gcd(a, b), c)`.
3. **Approach:** Reduce left-to-right. For LCM divide before multiplying.
4. **Solution:**
   ```cpp
   #include <vector>
   using int64 = long long;

   int64 gcdIter(int64 a, int64 b) {
       while (b) { int64 t = a % b; a = b; b = t; }
       return a;
   }

   std::pair<int64, int64> gcdLcmArray(const std::vector<int64>& a) {
       int64 g = 0, l = 1;                 // gcd of empty fold is 0
       for (int64 x : a) {
           g = gcdIter(g, x);
           l = l / gcdIter(l, x) * x;      // divide first: no overflow
       }
       return {g, l};
   }
   ```
5. **Complexity:** `O(n log V)` time (`V` = max magnitude), `O(1)` extra space.
6. **Edge cases:** Empty array; zero elements make `gcd = 0` and `lcm = 0`;
   watch LCM overflow — even `a/gcd*b` can overflow `long long` for large inputs.

## 3. Practice Problems

The master math problem list lives with the rest of the modular/combinatorics
practice in
[Lesson 27 — Practice](../27-combinatorics-and-modular-arithmetic/practice.md).
Work the **number-theory track** of that table first:

1. Count Primes (`n` primes below `n`) — Sieve of Eratosthenes.
2. Pow(x, n) — fast power — binary exponentiation.
3. Compute `a^b mod m` for huge `b` — `pow mod` + overflow.
4. Number of divisors of `n` — prime factorization.
5. GCD of an array / LCM of an array — Euclid, overflow-safe LCM.
6. Fibonacci in `O(log n)` — matrix exponentiation (the §4.2 teaser, fully).
7. Count lattice points / polygon area — cross product, shoelace.

After each solution, state its complexity out loud and list the edge cases you
tested (`n` small, `n` prime, all-equal elements, overflow-sized inputs).

## 4. Complexity Review

Self-quiz — say the answer before revealing it:

- Primality of a single `n` by trial division → `O(√n)` time, `O(1)` space.
- All primes up to `n` (sieve) → `O(n log log n)` time, `O(n)` space.
- Prime factorization by trial division → `O(√n)` time, `O(log n)` space.
- Euclid GCD → `O(log min(a, b))` time, `O(1)` space iterative.
- Fast exponentiation / `pow mod` → `O(log n)` time, `O(1)` space.
- Extended Euclid (and its modular inverse) → `O(log min(a, b))` time.
- Matrix exponentiation of a `k×k` matrix → `O(k³ log n)`; Fibonacci is `k = 2`.
- Cross-product orientation → `O(1)`; shoelace area of `n` vertices → `O(n)`.

The full table — including the combinatorics rows you will meet in Lesson 27 —
is in the [Complexity Analysis](README.md#7-complexity-analysis) section of the
explanation.

## 5. Common Mistakes

> [!WARNING]
> **Off-by-one in sieve bounds.** Primes are `> 1`, so set `isPrime[0] = isPrime[1] = false`.
> Mark only while `i * i <= n` (or `i <= n / i`), and start the inner loop at
> `i * i`. Using `i * i <= n` with 32-bit `int` overflows when `n` is large —
> promote to `long long`.

## 6. Key Takeaways

- `%` and integer division are the backbone of number theory in code — digit
  extraction, cyclic indexing, and every divisibility test reduce to them.
- Euclid's algorithm and binary exponentiation both run in `O(log n)` because
  they halve the problem each step — the same halving idea as binary search.
- The Sieve of Eratosthenes finds all primes up to `n` in `O(n log log n)`;
  start marking each prime's multiples at `p²`, not `2p`.
- From `n = ∏ pᵢ^{eᵢ}` the divisor count is `∏ (eᵢ + 1)` — factor first, then
  multiply the exponents-plus-one.
- Always write LCM as `a / gcd(a, b) * b`; divide before you multiply so the
  intermediate product cannot overflow.
- Use `long long` everywhere, and `__int128` (GCC/Clang) for products under a
  large modulus; reduce operands *before* the multiply, not after.
- Small geometry (squared distance, cross product, shoelace) is pure integer
  arithmetic — no floating point needed until the final answer.
- The modular half of the math toolkit — inverses, nCr, Catalan numbers — is
  next in [Lesson 27](../27-combinatorics-and-modular-arithmetic/README.md).

---

> **Next:** [Lesson 27 — Combinatorics & Modular Arithmetic](../27-combinatorics-and-modular-arithmetic/README.md)
