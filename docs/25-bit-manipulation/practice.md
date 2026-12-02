# Bit Manipulation — Practice

> **Lesson 25 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [12. Warm-Up Questions](#12-warm-up-questions)
- [13. Guided Exercises](#13-guided-exercises)
- [14. Practice Problems](#14-practice-problems)
- [15. Complexity Review](#15-complexity-review)
- [16. Common Mistakes](#16-common-mistakes)
- [17. Key Takeaways](#17-key-takeaways)
- [18. Further Reading](#18-further-reading)

---

## 12. Warm-Up Questions

Answer these from memory before checking the explanation.

- **Q.** Why does `n & (n-1) == 0` (with `n > 0`) test for a power of two?
  **A.** A power of two has exactly one set bit; subtracting one turns it into all
  ones below it, so the AND is zero.
- **Q.** How do you find a single unique number among duplicates?
  **A.** XOR everything; duplicate pairs cancel and the unique value remains.
- **Q.** How do you find **two** unique numbers among duplicates?
  **A.** XOR gives `a ^ b`; partition on the lowest differing bit and XOR each side.
- **Q.** What does `n & -n` compute? **A.** The lowest set bit of `n`.
- **Q.** How many subsets does an `n`-element set have, and how do masks generate
  them? **A.** `2ⁿ`; iterate `mask` from `0` to `2ⁿ-1` and read each bit.
- **Q.** Why is `x << k` a multiplication by `2ᵏ`? **A.** Each shift moves a bit to
  the next higher power-of-two weight.
- **Q.** What's the fastest way to count set bits? **A.** A hardware popcount
  (`__builtin_popcount` / `BitOperations.PopCount`); otherwise Kernighan's trick.

## 13. Guided Exercises

### Example 1 — Single Number via XOR

1. **Problem:** An array has every element appearing exactly twice except one.
   Find the element that appears once, in O(n) time and O(1) space.
2. **Intuition:** XOR of a value with itself is zero, and XOR with zero is
   identity. Every duplicate annihilates its partner.
3. **Approach:** Fold the entire array with `^`. Order does not matter because XOR
   is commutative and associative.
4. **Solution:**
   ```cpp
   int singleNumber(const std::vector<int>& nums) {
       int acc = 0;
       for (int v : nums) acc ^= v;
       return acc;
   }
   ```
5. **Complexity:** O(n) time, O(1) space.
6. **Edge cases:** A single-element array returns that element (it XORs with the
   initial `0`). Empty input returns `0`.

### Example 2 — Count Set Bits (Brian Kernighan)

1. **Problem:** Return the number of `1`s in the binary representation of `n`.
2. **Intuition:** `n & (n - 1)` erases exactly one set bit — the lowest. Each
   iteration removes one, so the loop count equals the answer.
3. **Approach:** Loop while `n != 0`, applying `n &= n - 1` and incrementing a
   counter.
4. **Solution:**
   ```cpp
   int countSetBits(std::uint32_t n) {
       int count = 0;
       while (n) {
           n &= (n - 1);   // clear lowest set bit
           ++count;
       }
       return count;
   }
   ```
5. **Complexity:** O(popcount) time — fewer iterations than the O(32) naive loop
   when few bits are set; O(1) space.
6. **Edge cases:** `n = 0` returns `0` without entering the loop. For signed
   inputs, cast to an unsigned type first.

### Example 3 — Subsets via Bitmask

1. **Problem:** Given a distinct array, return all `2ⁿ` subsets.
2. **Intuition:** An integer from `0` to `2ⁿ-1` is a perfect "include/exclude"
   decision list for `n` items; bit `i` says whether item `i` is in the subset.
3. **Approach:** For each `mask`, scan the `n` bits; if bit `i` is set, append
   `a[i]`.
4. **Solution:**
   ```cpp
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
   ```
5. **Complexity:** O(n · 2ⁿ) time, O(n · 2ⁿ) space for the output.
6. **Edge cases:** `n = 0` yields one empty subset. Keep `n ≤ 30` for 32-bit `int`
   masks; use `std::uint64_t` for up to 63 items.

## 14. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Check if a number is a power of two | Easy | `n & (n-1)` |
| 2 | Count set bits in an integer | Easy | Kernighan / popcount |
| 3 | Find the single number in a duplicate array | Easy | XOR identity |
| 4 | Swap two numbers without a temporary | Easy | XOR swap |
| 5 | Find the two unique numbers among duplicates | Medium | XOR + partition bit |
| 6 | Generate all subsets of a set | Medium | Bitmask enumeration |
| 7 | Find the missing number in `0..n` | Medium | XOR folding |
| 8 | Compute set parity / odd-occurring element | Medium | XOR parity |
| 9 | Enumerate all submasks of a mask | Hard | `(sub-1) & mask` |
| 10 | Generate Gray code sequence | Hard | `n ^ (n >> 1)` |
| 11 | Count bits for `0..n` (DP + bit tricks) | Hard | Bit DP |
| 12 | Bitmask DP: assignment / TSP variant | Hard | Masks + DP (Lesson 23) |

## 15. Complexity Review

| Operation | Time | Space |
|-----------|------|-------|
| Set / clear / toggle / test a bit | O(1) | O(1) |
| `n & (n-1)` (clear lowest bit) | O(1) | O(1) |
| `n & -n` (isolate lowest bit) | O(1) | O(1) |
| Power-of-two test | O(1) | O(1) |
| Count bits (naive scan of width `W`) | O(W) | O(1) |
| Count bits (Kernighan) | O(popcount) | O(1) |
| Count bits (builtin / `BitOperations`) | O(1) | O(1) |
| Multiply / divide by `2ᵏ` | O(1) | O(1) |
| Enumerate all submasks of a mask | O(2ᵏ) | O(1) extra |
| Generate all subsets of `n` items | O(n · 2ⁿ) | O(n · 2ⁿ) |
| Single-number XOR | O(n) | O(1) |

## 16. Common Mistakes

> [!WARNING]
> **Signed right shift on negatives is implementation-defined.** `>>` on a negative
> signed value may sign-extend or zero-fill depending on the platform. Cast to the
> matching unsigned type before shifting right.

> [!WARNING]
> **Precedence: `&` binds looser than `==`.** `n & 1 == 0` parses as
> `n & (1 == 0)`, i.e. `n & 0`. Always parenthesize: `(n & 1) == 0`.

> [!WARNING]
> **Shifting by the type's width is undefined behavior.** For a 32-bit `int`,
> `x << 32` is UB, not zero. Guard with `k < width`, or use unsigned widths and
> mask `k & 31`.

> [!WARNING]
> **Left-shifting a negative signed value is UB.** `-1 << 1` is undefined in C++17.
> Work with `std::uint32_t` / `std::uint64_t` masks.

> [!WARNING]
> **Do not assume two's complement portability in the standard.** C++20 finally
> mandates two's complement, but older code must not assume `-x == ~x + 1`, integer
> overflow wrapping, or arithmetic right shift. Use `std::make_unsigned` and
> unsigned arithmetic for defined wrapping.

> [!WARNING]
> **XOR swap aliasing.** `a ^= b; b ^= a; a ^= b;` corrupts the value to `0` if
> `a` and `b` are the same object. Prefer `std::swap`.

## 17. Key Takeaways

- A bit at position `k` has weight `2ᵏ`; bit `0` is the LSB.
- Two's complement stores negatives as `~x + 1`, giving one zero and wrapping
  overflow.
- `n & (n-1)` clears the lowest set bit; `n & -n` isolates it.
- `n & (n-1) == 0` (with `n > 0`) tests power-of-two.
- XOR cancels duplicates: find unique values with a single pass.
- A bitmask enumerates subsets; `(sub-1) & mask` walks submasks.
- Left shift multiplies by `2ᵏ`; unsigned right shift floor-divides by `2ᵏ`.
- **Parenthesize** mixed `&`/`|`/`^` with `==`, and never shift by the full width.

## 18. Further Reading

- [cppreference — Bitwise operators](https://en.cppreference.com/w/cpp/language/operator_arithmetic) — precise C++ semantics and precedence.
- [cppreference — `std::bitset::count`](https://en.cppreference.com/w/cpp/utility/bitset/count) — portable popcount without builtins.
- [Wikipedia — Bitwise operation](https://en.wikipedia.org/wiki/Bitwise_operation) — operators and truth tables.
- [Wikipedia — Two's complement](https://en.wikipedia.org/wiki/Two%27s_complement) — sign encoding and overflow behavior.
- [Wikipedia — Hamming weight](https://en.wikipedia.org/wiki/Hamming_weight) — popcount algorithms and `n & (n-1)`.
- Hacker's Delight, Henry S. Warren Jr. — the definitive catalogue of bit tricks.

---

> **Next:** [Lesson 26 — Number Theory](../26-number-theory/README.md)
