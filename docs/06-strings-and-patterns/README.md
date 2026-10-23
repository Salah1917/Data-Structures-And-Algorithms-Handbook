# Strings & Patterns

> **Lesson 06 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — A **string** is an array of characters, so indexing is O(1) and
> middle edits are O(n) — but careless copying makes string code accidentally
> quadratic. Learn the two-pointer and sliding-window patterns and you can turn
> most O(n²) string scans into a single O(n) pass.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Formal Definition](#2-formal-definition)
- [3. String Basics and Copy Costs](#3-string-basics-and-copy-costs)
- [4. Common Patterns](#4-common-patterns)
- [5. Worked Examples](#5-worked-examples)
- [6. Pattern Matching](#6-pattern-matching)

---

## 1. Intuition

A **string** is just an array of characters, so everything you learn about arrays
applies to strings — with one twist: strings are read as text, so copying them
carelessly is a classic performance trap.

That single sentence drives the whole lesson. Because a string is contiguous
characters, two indexes moving inward can test a palindrome, and a moving window
can track the longest substring property without ever rescanning — but because
`s = s + c` copies the entire buffer each time, building a string character by
character in a loop is accidentally O(n²).

## 2. Formal Definition

- **String** — a sequence of characters. In C it is a `char` array ending in the
  **null terminator** `'\0'`; in C++ `std::string` owns its buffer and tracks
  length, so it can hold embedded `'\0'` bytes too.

A string supports the same operations as an array: O(1) indexed access and O(n)
insertion/deletion in the middle. Unlike a raw array, `std::string` manages a
heap buffer, which is where the copy costs come from.

## 3. String Basics and Copy Costs

### A short C# note

```csharp
using System.Text;

// C# arrays are fixed-size reference types; List<T> is the dynamic equivalent.
int[] arr = new int[5];
List<int> list = new List<int>();          // List<T>.Add is O(1) amortized
list.Add(1);

// StringBuilder avoids O(n^2) string concatenation in a loop.
var sb = new StringBuilder();
for (int i = 0; i < 1000; i++) sb.Append(i);
string s = sb.ToString();                  // one allocation, not 1000

// Span<T> is a stack-only, zero-copy view over contiguous memory.
ReadOnlySpan<char> span = s.AsSpan(0, 10);
```

`Span<T>`/`ReadOnlySpan<T>` are C#'s answer to C++'s `string_view`: they slice
without allocating, whereas a normal `Substring` copies.

> [!TIP]
> **`std::string_view` does not own memory.** It is a pointer + length. Never
> return a `string_view` into a local `std::string` that is about to die; the
> view becomes a dangling reference.

## 4. Common Patterns

### 4.1 Two pointers — moving toward each other

Use on a **sorted** array to find a pair, or to test a palindrome. One index
starts at the left, one at the right; each comparison eliminates one element.

```mermaid
flowchart TD
    Start["L = 0, R = n - 1"] --> Cmp{"compare a[L] + a[R] with target"}
    Cmp -->|"equal"| Found["Pair found"]
    Cmp -->|"sum too small"| Inc["L = L + 1 — need larger"]
    Cmp -->|"sum too large"| Dec["R = R - 1 — need smaller"]
    Inc --> Again["Loop while L < R"]
    Dec --> Again
    Again --> Cmp
```

*Figure 1 — Each step shrinks the search window by one, giving a single O(n) pass.*

```cpp
// Two Sum II — array is sorted ascending. Returns indices or empty.
std::vector<int> twoSumSorted(const std::vector<int>& a, long long target) {
    int lo = 0, hi = static_cast<int>(a.size()) - 1;
    while (lo < hi) {
        long long sum = a[lo] + a[hi];   // widen to long long: avoid overflow
        if (sum == target) return {lo, hi};
        if (sum < target) ++lo;
        else --hi;
    }
    return {};
}
```

### 4.2 Two pointers — same direction (read / write)

One pointer **reads** every element; the other **writes** kept elements into the
front of the same buffer. This removes elements in place with O(1) extra space.

```mermaid
flowchart LR
    subgraph Scan["Same-direction two pointers"]
        direction LR
        R["read ->"]
        W["write ->"]
    end
    R -->|"value to keep"| W
    R -->|"value to drop"| Skip["write stays put"]
```

*Figure 2 — The write pointer never overtakes the read pointer, so the buffer is safe to reuse.*

```cpp
// Remove duplicates from a SORTED array in place; returns new length.
int removeDuplicates(std::vector<int>& a) {
    if (a.empty()) return 0;
    int write = 1;
    for (int read = 1; read < static_cast<int>(a.size()); ++read)
        if (a[read] != a[write - 1])        // keep only new values
            a[write++] = a[read];
    return write;                           // first `write` entries are unique
}
```

**Dutch national flag / partition** is the three-way version: `lo` grows the 0s,
`hi` shrinks the 2s, and `mid` scans the 1s.

```cpp
// Group values into < pivot, == pivot, > pivot (here 0/1/2) in one pass.
void sortColors(std::vector<int>& a) {
    int lo = 0, mid = 0, hi = static_cast<int>(a.size()) - 1;
    while (mid <= hi) {
        if (a[mid] == 0)      std::swap(a[lo++], a[mid++]);
        else if (a[mid] == 1) ++mid;
        else                  std::swap(a[mid], a[hi--]);
    }
}
```

### 4.3 Sliding window — fixed size

Keep a window of exactly `k` elements; slide it right by adding the incoming
element and removing the outgoing one. Every element enters and leaves once.

```mermaid
flowchart LR
    A["[a b c] d e f"] -->|"slide right"| B["a [b c d] e f"]
    B -->|"slide right"| C["a b [c d e] f"]
    C -->|"slide right"| D["a b c [d e f]"]
```

*Figure 3 — A fixed window of size 3 slides one step at a time; add `a[i]`, drop `a[i-k]`.*

```cpp
// Maximum sum of any contiguous subarray of length k.
long long maxSumFixed(const std::vector<int>& a, int k) {
    if (k <= 0 || static_cast<int>(a.size()) < k) return 0;
    long long window = 0;
    for (int i = 0; i < k; ++i) window += a[i];
    long long best = window;
    for (int i = k; i < static_cast<int>(a.size()); ++i) {
        window += a[i] - a[i - k];          // add new, drop old
        best = std::max(best, window);
    }
    return best;
}
```

### 4.4 Sliding window — variable size

Grow the right edge to include more, shrink the left edge while the window is
invalid. Both pointers move rightward, so the pass stays O(n).

```mermaid
flowchart TD
    R["Expand: add a[right], right++"] --> Check{"window valid?"}
    Check -->|"yes"| Update["Record the answer"]
    Check -->|"no"| Shrink["Shrink: remove a[left], left++"]
    Update --> R
    Shrink --> Check
```

*Figure 4 — The right edge always advances; the left edge catches up only as needed.*

## 5. Worked Examples

### Example 1 — Pair sum in a sorted array (two pointers)

1. **Problem:** Given an ascending array `a` and a `target`, return the indices
   `l < r` with `a[l] + a[r] == target`, or nothing if no such pair exists.
2. **Intuition:** The array is sorted, so a too-small sum means we must *increase*
   the smaller addend; a too-large sum means we must *decrease* the larger one.
3. **Approach:** Put `L` at `0`, `R` at `n−1`. If the sum is too small, `++L`
   (drop a small value for a bigger one). If too large, `--R`. Continue while
   `L < R`. Each step removes exactly one candidate, so at most `n` steps.
4. **Solution:**
   ```cpp
   std::vector<int> twoSumSorted(const std::vector<int>& a, long long target) {
       int lo = 0, hi = static_cast<int>(a.size()) - 1;
       while (lo < hi) {
           long long sum = a[lo] + a[hi];
           if (sum == target) return {lo, hi};
           if (sum < target) ++lo;
           else --hi;
       }
       return {};
   }
   ```
5. **Complexity:** O(n) time, O(1) extra space — versus O(n²) brute force or
   O(n) space for a hash map.
6. **Edge cases:** `n < 2` → empty; duplicates (`a = [2, 2]`, target `4`) work
   because `lo < hi`; sums exceeding `int` range are handled with `long long`.

### Example 2 — Longest substring without repeats (variable window)

1. **Problem:** Given a string `s`, return the length of the longest substring
   containing no repeated character.
2. **Intuition:** Keep a window `[left, right]` that is always duplicate-free.
   When a new character clashes with one already inside, jump `left` just past
   that character's previous position.
3. **Approach:** Store `last[c]` = the most recent index of character `c`.
   Move `right` through the string, and if `last[c] ≥ left`, set
   `left = last[c] + 1`. Update `last[c]` and record `right − left + 1`.
4. **Solution:**
   ```cpp
   int lengthOfLongestSubstring(const std::string& s) {
       std::vector<int> last(128, -1);          // ASCII table of last positions
       int best = 0, left = 0;
       for (int right = 0; right < static_cast<int>(s.size()); ++right) {
           unsigned char c = static_cast<unsigned char>(s[right]);
           if (last[c] >= left) left = last[c] + 1;   // evict the repeat
           last[c] = right;
           best = std::max(best, right - left + 1);
       }
       return best;
   }
   ```
5. **Complexity:** O(n) time — `left` and `right` each advance at most `n` times.
   O(1) extra space (128-slot table), or O(min(n, alphabet)) for general alphabets.
6. **Edge cases:** empty string → `0`; a string of all-distinct characters →
   `n`; blank spaces and punctuation are ordinary characters.

## 6. Pattern Matching

Substring search and pattern matching over text build directly on these two
patterns: a window slides across the text, and pointers compare characters while
skipping work when a mismatch is found. The handbook's dedicated treatment of
pattern matching — the **Rabin–Karp rolling hash** for string hashing — is listed
under Further Reading in the practice page.

---

> **Next:** [Practice — Strings & Patterns](practice.md)
