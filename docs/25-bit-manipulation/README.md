# Bit Manipulation

> **Lesson 25 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — Every integer is a row of bits. The operators `&`, `|`, `^`, `~`,
> `<<`, and `>>` act on those bits in parallel, so one CPU instruction can do the
> work of a loop. Master a handful of identities — `n & (n-1)`, `n & -n`,
> `n ^ n = 0` — and you can count, test, pack, and enumerate with elegant O(1) steps.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definition](#3-formal-definition)
- [4. Bitwise Operators](#4-bitwise-operators)
- [5. Core Bit Operations](#5-core-bit-operations)
- [6. Counting Bits](#6-counting-bits)
- [7. Classic Bit Tricks](#7-classic-bit-tricks)
- [8. XOR Tricks](#8-xor-tricks)
- [9. Bitmasks, Subsets & Gray Code](#9-bitmasks-subsets--gray-code)
- [10. Implementation (C++)](#10-implementation-c)
- [11. Complexity Analysis](#11-complexity-analysis)

---

## 1. Intuition

Picture a light switch panel with 32 switches. Each switch is either **on (1)** or
**off (0)**. A single integer is just the state of that entire panel — the number
`13` is the panel reading `0000...1101`.

Now imagine you had 32 hands. You could flip, check, or force any subset of the
switches **at the exact same instant**. That is what bitwise operators do: they act
on all 32 switches in parallel, in one machine instruction.

So why care? Three reasons:

- **Speed:** an operation that would be an `O(n)` loop can collapse into one `O(1)`
  instruction.
- **Compactness:** a `uint64_t` stores 64 independent `true/false` flags in 8 bytes.
- **Elegance:** a huge class of puzzles (unique numbers, subsets, missing values)
  has a one-line bit answer once you see the identity behind it.

> [!NOTE]
> Bit manipulation is not a niche trick. Hash functions, network protocols,
> compression, graphics, cryptography, and database internals all lean on it
> heavily.

## 2. Visual Model

An integer is a fixed-width *word* of bits. The **least significant bit (LSB)**
sits on the right at position `0`; the **most significant bit (MSB)** sits on the
left.

```mermaid
flowchart LR
    subgraph BYTE["The value 13 as an 8-bit byte (0000 1101)"]
        direction LR
        b7["bit 7<br/>0"] --- b6["bit 6<br/>0"] --- b5["bit 5<br/>0"] --- b4["bit 4<br/>0"] --- b3["bit 3<br/>1"] --- b2["bit 2<br/>1"] --- b1["bit 1<br/>0"] --- b0["bit 0 (LSB)<br/>1"]
    end
```

*Figure 1 — Bit layout: bit 0 is the LSB (weight 1), bit 3 is the MSB of `13`.*

Each bit position has a **weight** that is a power of two. The value is the sum of
the weights of the bits that are on:

| Bit position | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| Weight `2^pos` | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| `13` bits | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |

`8 + 4 + 1 = 13`. A group of **8 bits is a byte**; a machine's native width
(typically 32 or 64 bits) is a **word**.

## 3. Formal Definition

An **unsigned integer** treats every bit as a magnitude bit, so an `n`-bit value
ranges over `[0, 2ⁿ - 1]`.

A **signed integer** in two's complement reserves the MSB as a **sign bit**:
`0` means non-negative, `1` means negative. The value of an `n`-bit pattern is
computed as if the sign bit carries weight `-2ⁿ⁻¹` and every other bit its usual
positive weight. Thus an 8-bit signed value ranges over `[-128, 127]`.

**Two's complement** encodes a negative number `-x` as `~x + 1` (invert all bits
then add one).

```mermaid
flowchart LR
    P["+3 = 0000 0011"] --> INV["invert all bits: 1111 1100"] --> ADD["add 1: 1111 1101"] --> NEG["-3 = 1111 1101"]
```

*Figure 2 — Forming `-3` in two's complement: invert then add one.*

Two properties fall out for free, and both explain why the world uses this scheme:

- **Single zero.** `0000 0000` is zero; there is no separate `-0`. (`1111 1111`
  is `-1`.)
- **Wrapping arithmetic.** Adding `1` to `1111 1111` (`-1`) rolls over to
  `0000 0000` (`0`). Overflow is simply the discarded bit past the top; the result
  wraps modulo `2ⁿ`. This is why an 8-bit `int8_t 127 + 1` gives `-128`.

> [!TIP]
> The identity `-x == ~x + 1` is the single most useful two's-complement fact. It
> is why `x & -x` isolates the lowest set bit (Section 7).

## 4. Bitwise Operators

Six operators do all the work. They combine two numbers bit by bit (except `~`,
which is unary).

| Operator | Name | Rule (per bit) | Example `a=0110, b=0011` |
|----------|------|----------------|--------------------------|
| `&` | AND | `1` only if **both** bits are `1` | `0010` |
| `\|` | OR | `1` if **either** bit is `1` | `0111` |
| `^` | XOR | `1` if the bits **differ** | `0101` |
| `~` | NOT | flip every bit | `~a = 1001` (4-bit) |
| `<<` | left shift | drop high bits, fill low with `0` | `a << 1 = 1100` |
| `>>` | right shift | depends on signedness (below) | `a >> 1 = 0011` |

Below is a truth table for the three binary logical operators:

```mermaid
flowchart TD
    S["inputs A and B"] --> AND["A & B<br/>1 1 -> 1, else 0"]
    S --> OR["A | B<br/>0 0 -> 0, else 1"]
    S --> XOR["A ^ B<br/>differ -> 1, same -> 0"]
```

*Figure 3 — The three binary logic gates act independently on each bit position.*

### Left shift `<<`

`x << k` multiplies `x` by `2ᵏ`. Bits shifted off the top are discarded.

### Right shift `>>` — logical vs arithmetic

For an **unsigned** type, `>>` is a **logical shift**: vacated high bits are filled
with `0`. For a **signed** type, most compilers use an **arithmetic shift**: the
sign bit is replicated into the vacated high bits, preserving the sign. In C++,
shifting a negative signed value right is implementation-defined (not UB), but you
should never rely on it.

```mermaid
flowchart LR
    L["unsigned logical: 1001 >> 1 = 0100"]
    A["signed arithmetic: 1001 >> 1 = 1100 (sign kept)"]
```

*Figure 4 — Logical shift inserts zeros; arithmetic shift replicates the sign bit.*

> [!WARNING]
> Shifting by the width of the type or more is **undefined behavior**. On a 32-bit
> `int`, `x << 32` and `x >> 40` are not "zero" — they are UB.

## 5. Core Bit Operations

The four primitive moves on a single bit at position `k` (`0`-indexed):

| Goal | Expression | Why it works |
|------|------------|--------------|
| Set (force to 1) | `x \|= (1u << k)` | OR with a lone `1` at `k` |
| Clear (force to 0) | `x &= ~(1u << k)` | AND with all-ones except `k` |
| Toggle (flip) | `x ^= (1u << k)` | XOR with a lone `1` at `k` |
| Test (read) | `(x >> k) & 1u` | shift bit `k` down, mask it |
| Get k-th bit | `(x >> k) & 1u` | same as test |
| Set when condition | `x ^= (-cond ^ x) & (1u << k)` | branch-free conditional set |

```mermaid
flowchart TD
    X["x = 0101 1010"]
    X --> S["set bit 2:   x | (1<<2)  = 0101 1110"]
    X --> C["clear bit 1: x & ~(1<<1) = 0101 1000"]
    X --> T["toggle bit 0:x ^ (1<<0)  = 0101 1011"]
```

*Figure 5 — Three operations on the same value `0x5A`: set, clear, and toggle.*

A handy memory aid:

- **Set** = OR with a 1.
- **Clear** = AND with a 0 (i.e. AND with NOT).
- **Toggle** = XOR with a 1.
- **Test** = AND with a 1, then compare to 0.

## 6. Counting Bits

Given `n`, how many of its bits are `1`? This is the **population count**
("popcount").

**Naive:** loop over all `W` bit positions and test each one — O(W) where `W` is
the word width (e.g. 32).

**Brian Kernighan's trick:** the expression `n & (n - 1)` clears the *lowest set
bit* of `n`. Repeat until `n` is zero; the number of iterations equals the number
of set bits, so it is O(popcount) — fast when bits are sparse.

```mermaid
flowchart LR
    A["n = 1011 0100"] --> B["n-1 = 1011 0011"] --> C["n & (n-1) = 1011 0000<br/>lowest set bit cleared"]
```

*Figure 6 — `n & (n-1)` removes exactly the lowest set bit each call.*

**Hardware/builtin:** CPUs have a dedicated popcount instruction. GCC/Clang expose
`__builtin_popcount`. A fully portable C++17 option is `std::bitset<W>(n).count()`.

## 7. Classic Bit Tricks

These identities are the vocabulary of the topic. All run in O(1) except where
noted.

| Trick | Expression | Effect |
|-------|------------|--------|
| Power-of-two test | `n > 0 && (n & (n - 1)) == 0` | true iff `n` is a power of two |
| Lowest set bit | `n & -n` | isolates the lowest `1` bit |
| Clear lowest set bit | `n & (n - 1)` | removes the lowest `1` bit |
| Test power-of-two (alt) | `n & (n - 1)` is 0 | same as above but needs `n > 0` |
| Isolate all but lowest | `n & (n - 1)` vs `n` | differ by the lowest bit |
| Multiply by `2ᵏ` | `n << k` | left shift |
| Divide by `2ᵏ` (floor) | `n >> k` for unsigned | right shift |
| Swap two values | `a ^= b; b ^= a; a ^= b;` | no temp variable |
| Toggle a k-bit range | `x ^ (((1<<(r-l+1))-1) << l)` | flips bits `l..r` |
| Extract a bit range | `(x >> l) & ((1u << len) - 1)` | compiles bits `l..l+len-1` |
| Gray code | `n ^ (n >> 1)` | adjacent codes differ by one bit |

Let's verify a couple by hand.

**Power of two.** A power of two has exactly one set bit. Subtracting 1 turns that
single `1` into all `1`s below it: `8 = 1000`, `7 = 0111`, so `8 & 7 = 0`. Any
number with two or more set bits keeps at least one set bit in `n - 1`, so the AND
stays nonzero.

**Lowest set bit.** `-n == ~n + 1`. Adding 1 to `~n` flips everything up to and
including the lowest `1` bit of `n` and leaves the higher bits inverted, so
`n & -n` keeps only that bit.

## 8. XOR Tricks

XOR is the star of bit puzzles because of three identities:

- `x ^ 0 = x` (zero is the identity)
- `x ^ x = 0` (a value cancels itself)
- XOR is **commutative** and **associative** (order does not matter)
- `x ^ x ^ x = x` (self-inverse: XOR twice restores)

### Find the single unique number

If every number appears **twice** except one, XOR them all. Pairs cancel
(`x ^ x = 0`), and the lone value survives.

```mermaid
flowchart LR
    A["nums = 4 1 2 1 2"] --> B["4 ^ 1 = 5"] --> C["5 ^ 2 = 7"] --> D["7 ^ 1 = 6"] --> E["6 ^ 2 = 4"] --> F["result = 4"]
```

*Figure 7 — XOR flow: duplicate values cancel pairwise, leaving the unique one.*

### Find two unique numbers

XOR everything to get `d = a ^ b` (the two unique values). The lowest set bit of
`d` is a position where `a` and `b` differ. Partition all numbers on that bit and
XOR each partition separately — the two results are `a` and `b`.

### Parity, swap, missing number

- **Parity of a set:** XOR all set-membership bits; `1` means an odd count.
- **Swap without temp:** `a ^= b; b ^= a; a ^= b;` (classic, but **UB if `a` and
  `b` are the same variable** — use `std::swap` in real code).
- **Missing number:** XOR all indices `0..n` with all array values; everything
  cancels except the missing one.

## 9. Bitmasks, Subsets & Gray Code

A **bitmask** is an integer whose bits select elements of a set. With `n` items,
mask `0..2ⁿ-1` enumerates every subset: bit `i` set means "item `i` is included".

**Iterate all subsets:**

```cpp
for (int mask = 0; mask < (1 << n); ++mask) { /* mask is a subset */ }
```

**Enumerate all submasks of a mask** (useful in SOS DP / bitmask DP): the trick
`sub = (sub - 1) & mask` visits every submask in decreasing order.

```mermaid
flowchart TD
    M["mask = 1010 (10)"] --> S0["sub = 1010"]
    S0 --> S1["(sub-1) & mask = 1000"]
    S1 --> S2["(sub-1) & mask = 0010"]
    S2 --> S3["(sub-1) & mask = 0000 (stop)"]
```

*Figure 8 — Submask enumeration of `1010` visits `1010, 1000, 0010, 0000`.*

> [!NOTE]
> Bitmask DP (Lesson 23) uses exactly this machinery: the integer state *is* the
> index into your DP table. See [Classic Dynamic Programming](../23-classic-dynamic-programming/README.md).

## 10. Implementation (C++)

A complete, compilable C++17 program that packs the core techniques.

```cpp
#include <cstdint>
#include <iostream>
#include <vector>

// ---- Core single-bit operations (0-indexed k) ----
inline int  setBit(int x, int k)    { return x | (1 << k); }
inline int  clearBit(int x, int k)  { return x & ~(1 << k); }
inline int  toggleBit(int x, int k) { return x ^ (1 << k); }
inline bool testBit(int x, int k)   { return ((x >> k) & 1) != 0; }

// ---- Counting set bits ----
int popcountNaive(std::uint32_t n) {
    int c = 0;
    for (int i = 0; i < 32; ++i) if ((n >> i) & 1u) ++c;  // O(width)
    return c;
}

int popcountKernighan(std::uint32_t n) {
    int c = 0;
    while (n) { n &= (n - 1); ++c; }                       // O(popcount)
    return c;
}

// ---- Classic tricks ----
bool isPowerOfTwo(std::uint32_t n) { return n != 0 && (n & (n - 1)) == 0; }
std::uint32_t lowestSetBit(std::uint32_t n) { return n & (~n + 1u); } // n & -n

// ---- XOR: single unique number ----
int singleNumber(const std::vector<int>& nums) {
    int acc = 0;
    for (int v : nums) acc ^= v;   // duplicates cancel
    return acc;
}

// ---- Subsets via bitmask ----
std::vector<std::vector<int>> subsets(const std::vector<int>& a) {
    int n = static_cast<int>(a.size());
    std::vector<std::vector<int>> out;
    for (int mask = 0; mask < (1 << n); ++mask) {
        std::vector<int> cur;
        for (int i = 0; i < n; ++i)
            if (mask & (1 << i)) cur.push_back(a[i]);
        out.push_back(cur);
    }
    return out;
}

int main() {
    int x = 0x5A;                                  // 0101 1010
    std::cout << "set b2:   " << setBit(x, 2)   << '\n';  // 90 -> 94
    std::cout << "clear b1: " << clearBit(x, 1) << '\n';  // 90 -> 88
    std::cout << "toggle b0:" << toggleBit(x, 0)<< '\n';  // 90 -> 91
    std::cout << "test b3:  " << testBit(x, 3)  << '\n';  // 1
    std::cout << "popcount: " << popcountKernighan(x) << '\n'; // 4
    std::cout << "pow2(64): " << isPowerOfTwo(64) << '\n';     // 1

    std::cout << "single:   " << singleNumber({4, 1, 2, 1, 2}) << '\n'; // 4

    for (auto& s : subsets({1, 2, 3})) {
        std::cout << '{';
        for (int v : s) std::cout << v << ' ';
        std::cout << "} ";
    }
    std::cout << '\n';
    return 0;
}
```

A short C# note — .NET exposes the same primitives as hardware intrinsics:

```csharp
using System.Numerics;

uint n = 0b1011_0100u;
int count   = BitOperations.PopCount(n);          // number of set bits
bool pow2   = BitOperations.IsPow2(n);            // power-of-two test
int lead    = BitOperations.LeadingZeroCount(n);  // count high zeros
int trail   = BitOperations.TrailingZeroCount(n); // index of lowest set bit
```

Flags enums are the everyday use of bitfields in C#:

```csharp
[System.Flags]
enum Perm { None = 0, Read = 1, Write = 2, Execute = 4 }

Perm p = Perm.Read | Perm.Write;      // combine with OR
bool canWrite = (p & Perm.Write) != 0; // test with AND
```

## 11. Complexity Analysis

Bit operations run on a fixed-width word, so each `&`, `|`, `^`, `~`, shift, or
popcount instruction is treated as **O(1)** — the width `W` (32 or 64) is a
constant.

- **Single-bit set/clear/toggle/test:** O(1) time, O(1) space.
- **Counting bits:** O(W) naive, O(popcount) with Kernighan, O(1) with a hardware
  builtin.
- **Enumerating all subsets:** O(2ⁿ) masks, and building each subset of up to `n`
  items costs O(n) → O(n · 2ⁿ).
- **Enumerating all submasks of a mask:** total O(2ᵏ) across all masks where `k`
  is the set-bit count; summed over all masks it is O(3ⁿ).

---

> **Next:** [Practice — Bit Manipulation](practice.md)
