# Getting Started

> **Lesson 01 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — Data structures and algorithms (DSA) are the vocabulary of efficient
> software. This chapter shows you *why* they matter, *how* to use this handbook,
> and *how* to set up a C++17 toolchain so you can write your first program in the
> next ten minutes.

## Table of Contents

- [1. Why Data Structures and Algorithms Matter](#1-why-data-structures-and-algorithms-matter)
- [2. How to Use This Handbook](#2-how-to-use-this-handbook)
- [3. Learning Paths](#3-learning-paths)
- [4. Choosing a Language](#4-choosing-a-language)
- [5. Environment Setup](#5-environment-setup)
- [6. Your First C++ Program](#6-your-first-c-program)
- [7. Your First Algorithm](#7-your-first-algorithm)
- [8. How to Practice Effectively](#8-how-to-practice-effectively)
- [9. A Mental Model for Problem Solving](#9-a-mental-model-for-problem-solving)
- [10. Reading Complexity Notation](#10-reading-complexity-notation)
- [11. The Big Picture](#11-the-big-picture)
- [12. Recommended Study Schedule](#12-recommended-study-schedule)

---

## 1. Why Data Structures and Algorithms Matter

Every non-trivial program does two things: it **stores** data and it **transforms**
data. Data structures decide how you store; algorithms decide how you transform.
Getting both right is the difference between a feature that scales to a billion
rows and one that crawls.

Consider a real, concrete cost. Searching a sorted list of 1,000,000 IDs:

- **Linear scan** — up to 1,000,000 comparisons.
- **Binary search** — at most 20 comparisons.

That is a 50,000× difference on *the same data*, produced purely by choosing a
better algorithm. At production scale, these choices decide whether a page loads
in 40 ms or 40 seconds, and whether your cloud bill is $200 or $20,000 a month.

DSA matters for three practical reasons:

1. **Performance.** Complexity analysis (see [Chapter 01](../02-complexity-analysis/README.md))
   lets you predict scaling *before* you ship, not after an outage.
2. **Interviews.** Nearly every software-engineering interview uses DSA problems as
   a neutral, measurable proxy for problem-solving ability.
3. **Communication.** Shared vocabulary — "hash map", "BFS", "sliding window" —
   lets engineers describe solutions precisely instead of hand-waving.

> [!NOTE]
> You rarely implement a red-black tree at work. You *do* constantly decide
> "array vs. hash set vs. heap", and those decisions are exactly what this
> handbook trains.

## 2. How to Use This Handbook

Each chapter follows one repeatable rhythm. Read it left to right every time, and
your understanding compounds instead of fragmenting.

```mermaid
flowchart LR
    A["Intuition<br/>plain language"] --> B["Diagram<br/>see the shape"]
    B --> C["Definition<br/>precise terms"]
    C --> D["Code<br/>C++17"]
    D --> E["Complexity<br/>time and space"]
    E --> F["Practice<br/>solve problems"]
    F -.->|next chapter| A
```

*Figure 1 — The learning rhythm every chapter follows.*

Follow this loop for the whole book:

```mermaid
flowchart TD
    S["Pick a chapter"] --> R["Read Intuition and Diagrams"]
    R --> U["Study the Definition and Code"]
    U --> N["Note the Complexity table"]
    N --> P["Solve the Practice Problems"]
    P --> C{"Confident?"}
    C -->|Yes| Next["Move to the next chapter"]
    C -->|No| Revise["Re-read, re-code, ask why"]
    Revise --> P
    Next --> S
```

*Figure 2 — The read-practice-decide loop for using the handbook.*

> [!TIP]
> Always **type** every example by hand and run it. Reading code builds recognition;
> typing code builds the muscle memory that interviews actually test.

## 3. Learning Paths

You do not have to read every chapter to get value. Pick the path that matches
your goal.

```mermaid
flowchart TD
    Start{"What is your goal?"} --> B["Beginner<br/>build fundamentals"]
    Start --> I["Interview prep<br/>cover patterns fast"]
    Start --> CP["Competitive<br/>speed and range"]
    Start --> RV["Revision<br/>refresh quickly"]

    B --> B1["00 to 02, then 03 to 07, then 10"]
    I --> I1["01, 03 to 07, 10, 13 to 15, 18"]
    CP --> C1["01, 10, 14 to 17, 13, 09"]
    RV --> R1["19 then 18, jump as needed"]
```

*Figure 3 — Four suggested learning paths through the handbook.*

| Path | Who it is for | Suggested order |
|------|---------------|-----------------|
| Beginner | First exposure to DSA | 00 → 01 → 02 → 03 → 04 → 05 → 06 → 07 → 10 |
| Interview prep | Preparing for coding interviews | 01 → 03 → 04 → 05 → 06 → 07 → 10 → 13 → 14 → 15 → 18 |
| Competitive | Contests and timed problems | 01 → 10 → 14 → 15 → 16 → 17 → 13 → 09 |
| Revision | Quick refresh before an exam | 19 → 18 → any chapter as needed |

## 4. Choosing a Language

This handbook uses **C++ (C++17)** as its primary language for one reason: it makes
performance and memory *visible*. When you write `std::vector<int>`, the elements
are contiguous; when you pass by reference, no copy happens. That transparency is
what teaches DSA honestly.

> [!NOTE]
> **A note on C#.** The handbook shows short **C#** equivalents where they add
> insight — for example .NET collections like `Dictionary<K,V>` and `SortedSet<T>`,
> or LINQ. The data-structure *ideas* are language-agnostic; only the syntax and
> the runtime's conveniences change.

| Aspect | C++17 | C# (.NET 6+) |
|--------|-------|--------------|
| Memory model | Manual, on the stack or heap | Managed, garbage-collected |
| Primary dynamic array | `std::vector<T>` | `List<T>` |
| Primary hash map | `std::unordered_map<K,V>` | `Dictionary<K,V>` |
| Ordered map | `std::map<K,V>` | `SortedDictionary<K,V>` |
| Risk to watch | Undefined behavior, dangling pointers | Boxing, delegate allocations |

## 5. Environment Setup

You need exactly three things: a **compiler**, an **editor**, and a **terminal**.

```mermaid
flowchart TD
    OS{"Your OS?"} --> W["Windows"]
    OS --> M["macOS"]
    OS --> L["Linux"]

    W --> W1["MSVC via Visual Studio<br/>or g++ via MSYS2 / MinGW-w64"]
    M --> M1["clang via Xcode Command Line Tools<br/>or g++ via Homebrew"]
    L --> L1["g++ via build-essential<br/>or clang via apt / dnf"]
```

*Figure 4 — Pick the C++ toolchain that matches your operating system.*

**Compilers (pick one):**

- **Windows:** MSVC (Visual Studio Installer → "Desktop development with C++") or
  `g++` through [MSYS2](https://www.msys2.org/) / MinGW-w64.
- **macOS:** `xcode-select --install` gives you `clang++`; `brew install gcc` adds `g++`.
- **Linux:** `sudo apt install build-essential` (Debian/Ubuntu) installs `g++`.

**Editors / IDEs:**

- **VS Code** — lightweight and cross-platform; install the *C/C++* extension.
- **CLion** — full-featured C++ IDE (free for students).
- **Visual Studio** — the natural choice on Windows with MSVC.

Verify your compiler and always compile with the standard and optimization flags:

```bash
g++ --version
# Compile a single file for C++17 with optimizations:
g++ -std=c++17 -O2 hello.cpp -o hello
```

| Flag | Meaning |
|------|---------|
| `-std=c++17` | Use the C++17 standard |
| `-O2` | Enable a safe, strong level of optimization |
| `-Wall -Wextra` | Turn on helpful warnings (recommended while learning) |
| `-o hello` | Name the output executable `hello` |

> [!WARNING]
> Without `-std=c++17`, an older compiler may default to C++14 and reject modern
> syntax. If a snippet fails to compile, check your standard flag first.

## 6. Your First C++ Program

Here is the complete, compilable classic. Save it as `hello.cpp`.

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, DSA!\n";
    return 0;
}
```

Build and run it:

```bash
g++ -std=c++17 -O2 hello.cpp -o hello
./hello        # macOS / Linux
hello.exe      # Windows PowerShell
```

Expected output:

```text
Hello, DSA!
```

The C# equivalent (top-level statements, .NET 6+):

```csharp
Console.WriteLine("Hello, DSA!");
```

> [!TIP]
> `std::cout` is the C++ standard output stream; `\n` is a fast newline. We use
> explicit `std::` in full examples so every symbol's origin is clear.

## 7. Your First Algorithm

A program that prints is not yet an *algorithm*. Here is a tiny one: compute the
**sum** and **maximum** of an array using only the standard library. This is your
first taste of the Intuition → Code → Complexity rhythm.

```cpp
#include <algorithm>
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> a = {3, 1, 4, 1, 5, 9, 2, 6};

    // Sum: visit each element exactly once.
    int total = std::accumulate(a.begin(), a.end(), 0);

    // Max: fold over the elements, keeping the larger so far.
    int largest = std::accumulate(
        a.begin(), a.end(), a.front(),
        [](int best, int x) { return std::max(best, x); });

    std::cout << "sum = " << total << '\n';
    std::cout << "max = " << largest << '\n';
    return 0;
}
```

```csharp
int[] a = { 3, 1, 4, 1, 5, 9, 2, 6 };
Console.WriteLine($"sum = {a.Sum()}");
Console.WriteLine($"max = {a.Max()}");
```

Both loops touch every element once, so the work grows linearly with the input:
**O(n) time, O(1) extra space**. You have just met [Chapter 01](../02-complexity-analysis/README.md)'s
central idea without the notation.

## 8. How to Practice Effectively

Passive reading feels productive and teaches almost nothing. These four habits
convert reading into skill:

1. **Deliberate practice.** Work problems *just above* your current level. If you
   solve a problem in under two minutes with no struggle, it is too easy.
2. **Spaced repetition.** Revisit a topic after 1 day, 3 days, 1 week, and 1 month.
   Schedule reviews of patterns, not just solved problems.
3. **Mock interviews.** Solve out loud with a timer, with no autocomplete, on a
   whiteboard or plain editor. Explaining while coding is a distinct skill.
4. **Progress tracking.** Keep a log: date, problem, pattern, result, and one
   sentence on *why* you got stuck. Patterns repeat; logs reveal yours.

> [!WARNING]
> The biggest trap is **reading solutions and feeling you understand them**. If you
> cannot reproduce a solution from a blank screen a day later, you did not learn it
> yet — schedule it for review.

## 9. A Mental Model for Problem Solving

When you meet a problem, run this loop. It prevents the two classic failure modes:
jumping to code too early, and freezing with no plan.

```mermaid
flowchart TD
    Read["Read carefully<br/>note constraints"] --> Ex["Work small examples<br/>by hand"]
    Ex --> BF["Design brute force<br/>get it correct"]
    BF --> Opt["Optimize<br/>find the bottleneck"]
    Opt --> Code["Code it up"]
    Code --> Test["Test edge cases"]
    Test --> Analyze["Analyze complexity"]
    Analyze -->|"too slow / wrong"| Opt
```

*Figure 5 — The seven-step problem-solving loop. Iterate freely.*

- **Read.** Constraints are a hint: `n ≤ 20` whispers exponential; `n ≤ 10⁵`
  demands O(n log n) or better.
- **Examples.** Solve one tiny case by hand; it exposes the pattern.
- **Brute force.** A correct slow solution beats a broken fast one — it is your oracle.
- **Optimize.** Find the repeated work and eliminate it (memoize, sort, use a hash map).
- **Code.** Translate the plan; keep names honest.
- **Test.** Empty input, one element, duplicates, extremes.
- **Analyze.** State the time and space complexity out loud.

## 10. Reading Complexity Notation

Throughout the handbook you will see expressions like **O(n)**, **O(n log n)**,
and **O(2ⁿ)**. `O(...)` is **Big-O notation**: it describes how cost grows as the
input size `n` grows, ignoring constant factors. It is the language of comparing
algorithms without running them.

You do not need the formal math to start. For now, read `O(n)` as "work grows in
proportion to the input" and `O(1)` as "work does not depend on input size". The
full treatment — including Θ (Theta) and Ω (Omega) — is the very next chapter.

> [!TIP]
> **Continue to [Chapter 01 — Complexity Analysis](../02-complexity-analysis/README.md).**
> It is the single most important chapter in the book; everything else uses its
> vocabulary.

## 11. The Big Picture

Here is the whole field on one page. You start at the foundations and climb; each
part builds on the one below it.

```mermaid
flowchart TD
    F["Foundations<br/>complexity, recursion, math"] --> Lin["Linear structures<br/>arrays, strings, lists, stacks, queues, hash tables"]
    Lin --> Hier["Trees and hierarchies<br/>BST, heaps, tries, segment trees"]
    Hier --> Gr["Graphs and core algorithms<br/>BFS, DFS, shortest paths, MST, sorting, searching"]
    Gr --> Tech["Techniques<br/>backtracking, DP, greedy, bits, number theory"]
    Tech --> Int["Interview and reference<br/>patterns, cheatsheets"]

    style F fill:#e3f2fd,stroke:#1565c0
    style Int fill:#e8f5e9,stroke:#2e7d32
```

*Figure 6 — The DSA roadmap, foundations to advanced, structured like this handbook.*

## 12. Recommended Study Schedule

A steady 45–60 minutes of *focused* work beats a weekend cram. This 8-week sample
assumes no prior DSA background; compress or stretch it to fit your life.

| Week | Focus | Chapters | Goal |
|------|-------|----------|------|
| 1 | Foundations | 00–01 | Read complexity fluently |
| 2 | Recursion | 02 | Trace any recursion tree |
| 3 | Linear structures | 03–04 | Master arrays and linked lists |
| 4 | Stacks, queues, hashing | 05–06 | Pick the right container |
| 5 | Trees and heaps | 07–08 | Traverse and balance |
| 6 | Graphs | 10 | BFS, DFS, shortest paths |
| 7 | Techniques | 13–15 | Backtracking, DP, greedy |
| 8 | Interview patterns | 18–19 | Timed mock interviews |

> [!NOTE]
> The schedule is a guide, not a contract. If a chapter's Practice Problems feel
> hard, spend another day — depth beats speed every time.

---

> **Next:** [Practice — Getting Started](practice.md)
