# Getting Started — Practice

> **Lesson 01 of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [Warm-up Questions](#warm-up-questions)
- [Guided Exercises](#guided-exercises)
- [Complexity Review](#complexity-review)
- [Common Mistakes](#common-mistakes)
- [Key Takeaways](#key-takeaways)
- [Practice Problems](#practice-problems)
- [Further Reading](#further-reading)

---

## Warm-up Questions

- Why can binary search find an ID in a sorted list of 1,000,000 entries in at
  most 20 comparisons, while a linear scan may need up to 1,000,000?
- What are the two things every non-trivial program does, and which one do data
  structures decide versus algorithms?
- Why does this handbook make **C++ (C++17)** its primary language instead of a
  more "convenient" one?
- In `O(n)`, what does the `O(...)` describe — raw speed, or how cost grows with
  the input size `n`?
- What three things do you need installed before you can write your first C++
  program?

## Guided Exercises

1. Set up the toolchain for your operating system following Figure 4, then run
   `g++ --version` to confirm the compiler is on your `PATH`.
2. Type the hello program from the explanation by hand, compile it once with
   `-O2` and once without, and note any difference in the command or the output.
3. Work through the seven-step problem-solving loop (Figure 5) on a tiny problem:
   read the constraints, solve a small example by hand, sketch a brute force,
   find the repeated work, code it, test the edge cases, and state the complexity.
4. Walk the read-practice-decide loop (Figure 2) on this very lesson: read the
   intuition and diagrams, study the code, note the complexity, then decide
   whether you are ready to move on or should re-read.

## Complexity Review

The first algorithm in this chapter visits each element exactly once, so its work
grows linearly with the input.

| Example | Time | Space |
|---------|------|-------|
| Sum and max of an array | O(n) | O(1) extra |

Read `O(n)` as "work grows in proportion to the input" and `O(1)` as "work does
not depend on input size". The full treatment — including Θ (Theta) and Ω
(Omega) — is the next lesson.

## Common Mistakes

> [!WARNING]
> Without `-std=c++17`, an older compiler may default to C++14 and reject modern
> syntax. If a snippet fails to compile, check your standard flag first.

> [!WARNING]
> The biggest trap is **reading solutions and feeling you understand them**. If you
> cannot reproduce a solution from a blank screen a day later, you did not learn it
> yet — schedule it for review.

## Key Takeaways

- DSA is about **scaling**: the same data can cost 50,000× more with the wrong algorithm.
- Every chapter follows **Intuition → Diagram → Definition → Code → Complexity → Practice**; follow the rhythm.
- Pick a **learning path** (beginner, interview, competitive, revision) instead of reading linearly by default.
- This handbook uses **C++17** to make performance visible; **C#** appears where it clarifies.
- Compile with **`g++ -std=c++17 -O2`** and always enable warnings while learning.
- Practice with **deliberate, spaced, out-loud** repetition and keep a progress log.
- Solve problems with the **seven-step loop**: read, examples, brute force, optimize, code, test, analyze.
- **O(...)** describes growth, not raw speed — and it is the language of [Chapter 01](../02-complexity-analysis/README.md).

## Practice Problems

| # | Exercise | Difficulty | Focus |
|---|----------|-----------|-------|
| 1 | Install a C++17 compiler and print `Hello, DSA!` | Easy | Toolchain setup |
| 2 | Compile the hello program with and without `-O2`; note any difference | Easy | Build flags |
| 3 | Extend the sum/max example to also compute the **minimum** | Easy | Folds and iteration |
| 4 | Write a function that returns the **average** and explain its complexity | Easy | Complexity basics |
| 5 | Search for an unsorted array's max using a manual loop, then with `std::max_element` | Medium | Standard library |
| 6 | Reverse an array in place; argue why it is O(n) time and O(1) space | Medium | In-place reasoning |
| 7 | Explain, in one paragraph, why binary search beats linear scan at scale | Medium | Growth intuition |
| 8 | Design your own 4-week study schedule for one learning path | Hard | Self-planning |

## Further Reading

- [cppreference.com](https://en.cppreference.com/) — the authoritative C++ standard-library reference.
- [cp-algorithms.com](https://cp-algorithms.com/) — competitive-programming algorithm tutorials.
- CLRS, *Introduction to Algorithms* (Cormen, Leiserson, Rivest, Stein) — the canonical DSA textbook.
- [Wikipedia: Introduction to Algorithms](https://en.wikipedia.org/wiki/Introduction_to_Algorithms) — overview of the CLRS material.

---

> **Next:** [Lesson 02 — Complexity Analysis](../02-complexity-analysis/README.md)
