# Strings & Patterns — Practice

> **Lesson 06 of 30** — [Explanation ←](README.md) · **Practice**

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

- What does `std::string` own and track that a raw C `char` array does not?
- Why is building a string with `s = s + c` inside a loop O(n²)?
- When can you use two pointers but **not** a sliding window?
- What property must a data set have for a shrinking sliding window to stay valid?
- What is the difference between `std::string` and `std::string_view`?

## Guided Exercises

1. Write a `isPalindrome` function using two pointers moving toward each other,
   and argue why it is O(n) time and O(1) space.
2. Implement same-direction two-pointer removal on a sorted string, keeping only
   the first occurrence of each character.
3. Apply the Dutch national flag partition to group values into `<`, `==`, and
   `>` a pivot in one pass.
4. Solve "longest substring without repeating characters" with a variable sliding
   window, tracking the last-seen index of each character.

## Complexity Review

| Operation / Technique | Time | Space |
|-----------------------|------|-------|
| In-place removal (two pointers) | O(n) | O(1) |
| Two pointers (pair sum, sorted) | O(n) | O(1) |
| Dutch national flag | O(n) | O(1) |
| Fixed-size sliding window | O(n) | O(1) |
| Variable sliding window | O(n) | O(k) |

## Common Mistakes

> [!WARNING]
> **O(n²) string concatenation.** Building a result with `s = s + c` in a loop
> copies the whole string each iteration: O(n²). Use `+=`, `push_back`, or
> `std::ostringstream` / `std::string::append`, and reserve capacity when the
> final size is known. The same trap exists for repeated `substr` calls, which
> copy — prefer `std::string_view` for read-only slices.

> [!TIP]
> **`std::string_view` does not own memory.** It is a pointer + length. Never
> return a `string_view` into a local `std::string` that is about to die; the
> view becomes a dangling reference.

## Interview Questions

- **Q.** When can you use two pointers but not a sliding window? **A.** Two
  pointers need sortedness (for pair/target problems); a sliding window needs a
  monotonic property (all-positive values) so shrinking never un-fixes validity.
  With negative values, reach for prefix sums + a hash map instead.
- **Q.** `std::string` vs `std::string_view`? **A.** `std::string` owns and
  manages a heap buffer; `std::string_view` is a non-owning, zero-copy view —
  cheap to pass, but its lifetime must outlive the data it points to.
- **Q.** How do you delete all occurrences of a value in O(n) with O(1) space?
  **A.** Same-direction two pointers (the erase-remove idiom): a read pointer
  scans, a write pointer compacts the survivors into the front.

## Key Takeaways

- **Two pointers** (opposite ends or same direction) turn many O(n²) scans into
  O(n) passes — often on sorted data.
- **Sliding window** is two pointers with an expand/shrink rule; it needs a
  monotonic (usually all-positive) property.
- Strings are character arrays: watch **copy costs** and prefer `string_view`,
  `StringBuilder`, or `Span<T>` to avoid O(n²) behavior.

## Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | Reverse an array in place | Easy | Two pointers (opposite) |
| 2 | Move all zeros to the end | Easy | Two pointers (same direction) |
| 3 | Maximum average subarray of size k | Easy | Fixed sliding window |
| 4 | Valid palindrome | Easy | Two pointers |
| 5 | Merge two sorted arrays | Easy | Two pointers |
| 6 | Two Sum II (sorted input) | Medium | Two pointers |
| 7 | Longest substring without repeating characters | Medium | Variable sliding window |
| 8 | Sort colors (Dutch national flag) | Medium | Three-way partition |
| 9 | Minimum window substring | Hard | Variable sliding window |
| 10 | Longest repeating substring with replacement | Hard | Sliding window + counting |

## Further Reading

- [cppreference.com — `std::string` and `std::string_view`](https://en.cppreference.com/w/cpp/string/basic_string_view)
- [cp-algorithms.com — String hashing (Rabin–Karp rolling hash)](https://cp-algorithms.com/string/string-hashing.html)

---

> **Next:** [Lesson 07 — Linked Lists](../07-linked-lists/README.md)
