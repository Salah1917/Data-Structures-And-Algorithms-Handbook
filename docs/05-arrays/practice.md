# Arrays — Practice

> **Lesson 05 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [Warm-up Questions](#warm-up-questions)
- [Guided Exercises](#guided-exercises)
- [Complexity Review](#complexity-review)
- [Common Mistakes](#common-mistakes)
- [Interview Questions](#interview-questions)
- [Key Takeaways](#key-takeaways)
- [Practice Problems](#practice-problems)
- [Further Reading](#further-reading)

---

## Warm-up Questions

- Why is array indexing O(1)?
- What is the difference between an array's **size** and its **capacity**?
- Why is inserting in the middle O(n) while appending at the end is O(1) amortized?
- What is the difference between a **subarray** and a **subsequence**?
- Why do prefix sums let you answer a range-sum query in O(1)?

## Guided Exercises

1. Use the address formula `address = base + i · sizeof(T)` to compute the address
   of `a[4]` given a base address of `0x1000` and `sizeof(int) = 4`.
2. Build the prefix-sum array `pre` for `a = [3, 1, 4, 1, 5]` and use it to answer
   `rangeSum(1, 3)`.
3. Encode the update "add `+5` to `a[1..3]`" as two difference-array boundary marks,
   then scan to recover the final array.
4. Trace Kadane's algorithm on `a = [-2, 1, -3, 4, -1, 2, 1, -5, 4]` and confirm the
   answer is `6` from the subarray `[4, -1, 2, 1]`.

## Complexity Review

| Operation / Technique | Time | Space |
|-----------------------|------|-------|
| Access `a[i]` | O(1) | O(1) |
| Linear search | O(n) | O(1) |
| Binary search (sorted) | O(log n) | O(1) |
| `push_back` | O(1) amortized | O(1) |
| Insert / delete middle | O(n) | O(1) |
| Reverse | O(n) | O(1) |
| Rotate by k | O(n) | O(1) |
| Merge two sorted arrays | O(n + m) | O(n + m) |
| Prefix-sum build | O(n) | O(n) |
| Prefix-sum range query | O(1) | O(1) |
| Difference-array range update | O(1) | O(n) |
| Subarray sum equals K | O(n) avg | O(n) |
| Kadane (max subarray) | O(n) | O(1) |

## Common Mistakes

> [!WARNING]
> **Off-by-one on boundaries.** Using `i <= size` reads one past the end
> (undefined behavior), and `while (lo < hi)` versus `lo <= hi` changes whether
> two-pointer/palindrome loops include the middle. Always double-check whether
> your range is `[l, r)` or `[l, r]` — prefix sums are the classic trap:
> `rangeSum(l, r) = pre[r+1] − pre[l]`.

> [!WARNING]
> **Integer overflow in sums.** Two large `int` values added can overflow before
> you compare. Widen the accumulator to `long long` (or Python-style big ints in
> other languages) before adding, and remember prefix sums of `n` values can
> exceed any single element's range.

## Interview Questions

- **Q.** Why is array indexing O(1)? **A.** The address is computed directly:
  `base + i·sizeof(T)` — one multiply and one add, independent of `n`.
- **Q.** Why is `push_back` called O(1) when it sometimes copies the whole
  buffer? **A.** It is O(1) *amortized*: doubling capacity makes the total copy
  work across `n` appends O(n), so the average per append is constant.
- **Q.** `std::vector` vs `std::array`? **A.** `std::array` is fixed-size on the
  stack with no heap allocation; `std::vector` is heap-backed and resizable.

## Key Takeaways

- Arrays give **O(1) random access** via address arithmetic; contiguity is what
  makes the CPU cache love them.
- **Insertion/deletion in the middle is O(n)** because of shifting; end
  operations are the cheap ones.
- Dynamic arrays grow geometrically, making appends **O(1) amortized**.
- **Prefix sums** answer range-sum queries in O(1); **difference arrays** apply
  range updates in O(1). They are duals.
- **Kadane** finds the maximum subarray sum in one pass and O(1) space.

## Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Best time to buy and sell a stock | Easy | Kadane / running min |
| 2 | Subarray sum equals K | Medium | Prefix sums + hash map |
| 3 | Maximum product subarray | Hard | Kadane variant |
| 4 | Range updates / range queries | Hard | Difference array |

## Further Reading

- [cppreference.com — `std::vector`](https://en.cppreference.com/w/cpp/container/vector)
- [cppreference.com — `<algorithm>` (`reverse`, `rotate`, `merge`, `remove`)](https://en.cppreference.com/w/cpp/algorithm)
- [Wikipedia — Prefix sum](https://en.wikipedia.org/wiki/Prefix_sum)
- [Wikipedia — Array data structure](https://en.wikipedia.org/wiki/Array_(data_structure))
- [Wikipedia — Maximum subarray problem (Kadane's algorithm)](https://en.wikipedia.org/wiki/Maximum_subarray_problem)
- CLRS, *Introduction to Algorithms*, Chapter 10 (Elementary Data Structures).

---

> **Next:** [Lesson 06 — Strings & Patterns](../06-strings-and-patterns/README.md)
