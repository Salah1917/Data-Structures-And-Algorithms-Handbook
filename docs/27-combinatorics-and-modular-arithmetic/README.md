# Combinatorics & Modular Arithmetic

> **Lesson 27 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — Modular arithmetic keeps values bounded like a clock: `+`, `−`,
> and `*` reduce freely, but division needs a **modular inverse** that exists
> only for coprime pairs. Combinatorics (nCr, Pascal's triangle, Catalan
> numbers, stars and bars) counts without brute force — precompute factorials
> mod `10^9 + 7` and every `nCr` query costs `O(1)`.

[Lesson 26 — Number Theory](../26-number-theory/README.md) built the
number-theory half of the toolkit: primes, GCD/LCM, factorization, and fast
exponentiation. This lesson completes the math pair: the modular arithmetic
that keeps numbers bounded, the inverse that lets you divide under a modulus,
and the combinatorics that counts astronomically large answers.

## Table of Contents

- [1. Visual Model](#1-visual-model)
- [2. Formal Definitions](#2-formal-definitions)
- [3. Modular Inverse](#3-modular-inverse)
- [4. Combinatorics](#4-combinatorics)

---

## 1. Visual Model

Modular arithmetic is a pipeline: raw (possibly overflowing) values get reduced,
combined, and reduced again.

```mermaid
flowchart LR
    A["raw value (may overflow int64)"] --> B["reduce mod m"]
    B --> C["combine with + - *"]
    C --> D["reduce mod m again"]
    D --> E["result in 0 .. m-1"]
    E -. "why bother?" .-> F["overflow-safe, hashable, countable"]
```

*Figure 1 — The modular arithmetic flow: reduce, operate, reduce.*

The same reduction explains three common uses:

| Use case | Why reduce mod `m` |
|----------|--------------------|
| Overflow prevention | Keep products inside 64-bit range |
| Hashing | Map any key into `0 .. capacity-1` |
| Counting | Report huge answers (e.g. number of paths) compactly |

## 2. Formal Definitions

### 2.1 Divisibility and modulo

`a` **divides** `b` (written `a | b`) if `b = a·k` for some integer `k`. The
**modulo** operation gives the remainder:

```text
b mod a = r    where   b = q·a + r,   0 <= r < a
```

C++'s `%` follows the *sign of the dividend*, so `-7 % 3 == -1`, not `2`. To get
a true non-negative remainder use `((x % m) + m) % m`.

### 2.2 Modular arithmetic properties

For any integers `a, b` and positive modulus `m`:

```text
(a + b) mod m = ((a mod m) + (b mod m)) mod m
(a - b) mod m = ((a mod m) - (b mod m) + m) mod m
(a * b) mod m = ((a mod m) * (b mod m)) mod m
```

**Addition, subtraction, and multiplication are safe to reduce early. Division is
not** — there is no `(a / b) mod m` rule. To divide, we multiply by the **modular
inverse** of `b` (Section 3).

> [!WARNING]
> `(a / b) mod m` is **not** `(a mod m) / (b mod m)`. With `b = 2, m = 5`,
> `4 / 2 = 2`, but `(4 / 2) mod 5` computed naively after reducing would be wrong
> the moment `a mod m` is odd. Always multiply by an inverse.

### 2.3 Number bases

A number in base `B` is a weighted sum of its digits: `dₖ…d₁d₀` equals
`Σ dᵢ·Bⁱ`. The three bases you meet constantly:

| Base | Name | Digits | Example |
|------|------|--------|---------|
| 2 | Binary | `0 1` | `1101₂ = 13` |
| 10 | Decimal | `0–9` | `13` |
| 16 | Hexadecimal | `0–9 A–F` | `0xD = 13` |

**Digit extraction** is repeated `%` and `/`:

```text
last digit of n (base B) = n % B
drop last digit          = n / B
```

That loop emits digits least-significant first; reversing them reads the number.

## 3. Modular Inverse

The **modular inverse** of `a` modulo `m` is an `x` with `a·x ≡ 1 (mod m)`. It
exists **iff `gcd(a, m) = 1`** (they are coprime).

- **Fermat's little theorem** (when `m` is **prime** and `m ∤ a`):
  `a^{m-1} ≡ 1 (mod m)`, so `a^{-1} ≡ a^{m-2} (mod m)`.
- **Extended Euclid** (any `m`, as long as coprime): solve `a·x + m·y = 1`; the
  returned `x` (adjusted mod `m`) is the inverse.

> [!WARNING]
> If `gcd(a, m) ≠ 1`, the inverse **does not exist** — `a` is a zero divisor in
> `Z/m`. Fermat's `a^{m-2}` silently gives a wrong answer when `m` is composite
> or `a` shares a factor with `m`. Always check coprime-ness with extended Euclid
> unless you *know* `m` is prime.

The extended-Euclid and `pow mod` machinery these two bullets rely on is in
[Lesson 26](../26-number-theory/README.md); both inverse routines appear in its
compilable implementation.

## 4. Combinatorics

### 4.1 Permutations and combinations

- **Permutations** (order matters), choose `r` of `n`:

  ```text
  P(n, r) = n! / (n - r)!
  ```

- **Combinations** (order ignored), choose `r` of `n`:

  ```text
  C(n, r) = n! / (r! · (n - r)!)
  ```

### 4.2 Pascal's triangle

Each entry is the sum of the two above it — a recurrence that avoids factorials
entirely: `C(n, r) = C(n-1, r-1) + C(n-1, r)`.

```mermaid
flowchart TD
    R0["1"]
    R1["1   1"]
    R2["1   2   1"]
    R3["1   3   3   1"]
    R4["1   4   6   4   1"]
    R0 --> R1 --> R2 --> R3 --> R4
    R3 -. "3 + 3 = 6" .-> R4
```

*Figure 2 — Pascal's triangle; row `n` row holds `C(n, 0..n)`.*

### 4.3 Factorials (and mod factorials)

`n!` grows fast, so we almost always store `n! mod p` and its inverse factorials
to answer `C(n, r) mod p` in `O(1)` after `O(n)` preprocessing:

```text
C(n, r) mod p = fact[n] · inv(fact[r]) · inv(fact[n - r]) mod p
```

This needs `n < p` for the factorial method to be valid (otherwise `fact[n] ≡ 0`).

### 4.4 Stars and bars

The number of ways to put `n` **identical** items into `k` **distinct** bins
(allowing empty bins) is:

```text
C(n + k - 1, k - 1)
```

This counts non-negative integer solutions to `x₁ + x₂ + … + xₖ = n`.

### 4.5 Catalan numbers

Catalan numbers count balanced structures — valid parentheses, distinct binary
trees, monotonic lattice paths:

```text
Cₙ = (1 / (n + 1)) · C(2n, n)
C₀ = 1,   Cₙ₊₁ = Σ Cᵢ · C_{n-i}
```

Sequence: `1, 1, 2, 5, 14, 42, 132, …`.

---

> **Next:** [Practice — Combinatorics & Modular Arithmetic](practice.md)
