<div align="center">

# 📘 Data Structures & Algorithms Handbook

**A comprehensive, visual, beginner-to-advanced handbook covering data structures, algorithms, problem-solving techniques, and coding-interview patterns.**

Learn the *why* before the *how* — every concept is explained with intuition, diagrams, and runnable code.

![Made with Markdown](https://img.shields.io/badge/Made%20with-Markdown-1f425f.svg)
![Diagrams: Mermaid](https://img.shields.io/badge/Diagrams-Mermaid-ff3670.svg)
![Language: C++17](https://img.shields.io/badge/Language-C%2B%2B17-00599C.svg)
![Language: C%23](https://img.shields.io/badge/Language-C%23-239120.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

</div>

---

## 📖 What is this?

This handbook is a single, self-contained resource that takes you from "what is an
array?" all the way to advanced dynamic programming, graph algorithms, and
interview-ready problem patterns. It is written to be read **top to bottom** or
used as a **reference** when you need a specific structure or technique.

It is organized as a **60-day course of 30 lessons**. Each lesson spans **two
days**: one day to **explain** the topic, and one day to **practice** it.

Every lesson follows the same rhythm:

> **Intuition → Diagram → Definition → Code → Complexity → Practice**

Code is written in **C++ (C++17)**, with **C#** shown where it clarifies a
different perspective (e.g. the .NET collections). All diagrams are written in
**Mermaid**, so they render directly on GitHub with zero build steps.

---

## 🎯 Who is this for?

- **Beginners** learning computer science fundamentals.
- **Students** preparing for data-structures & algorithms courses.
- **Interview candidates** revising patterns and complexity tradeoffs.
- **Self-taught developers** filling gaps in their fundamentals.
- **Competitive programmers** who need a fast reference.

---

## 🗺️ Table of Contents

A **60-day course of 30 lessons**. Each lesson has an explanation page
(`README.md`) and a practice page (`practice.md`).

### Part I — Foundations

| # | Lesson | What you'll learn |
|---|--------|-------------------|
| 01 | [Getting Started](docs/01-getting-started/README.md) | How to use the handbook, environment setup, learning paths |
| 02 | [Complexity Analysis](docs/02-complexity-analysis/README.md) | Big-O, Θ, Ω, time & space complexity, amortized analysis |
| 03 | [Recursion](docs/03-recursion/README.md) | Recursive thinking, base cases, recursion trees, the call stack |
| 04 | [Induction & Proofs](docs/04-induction-and-proofs/README.md) | Mathematical induction, strong induction, proving recursive code |
| 05 | [Arrays](docs/05-arrays/README.md) | Static/dynamic arrays, indexing, prefix sums, array algorithms |
| 06 | [Strings & Two Pointers](docs/06-strings-and-patterns/README.md) | Two pointers, sliding window, string algorithms, pattern matching |

### Part II — Linear Data Structures

| # | Lesson | What you'll learn |
|---|--------|-------------------|
| 07 | [Linked Lists](docs/07-linked-lists/README.md) | Singly, doubly, circular lists; reversal; fast & slow pointers |
| 08 | [Stacks & Queues](docs/08-stacks-and-queues/README.md) | LIFO, FIFO, deque, circular queue, monotonic stack |
| 09 | [Hashing & Collision Resolution](docs/09-hashing-and-collisions/README.md) | Hash functions, load factor, chaining vs open addressing |
| 10 | [Hash Tables in Practice](docs/10-hash-tables-in-practice/README.md) | `unordered_map`/`HashSet`, frequency maps, worked problems |

### Part III — Trees & Heaps

| # | Lesson | What you'll learn |
|---|--------|-------------------|
| 11 | [Trees & Traversals](docs/11-trees-and-traversals/README.md) | Terminology, binary trees, pre/in/post/level-order traversals |
| 12 | [Binary Search Trees](docs/12-binary-search-trees/README.md) | BST search, insert, delete, validity, ordered operations |
| 13 | [Balanced Trees](docs/13-balanced-trees/README.md) | AVL trees, red-black trees, rotations, balance factors |
| 14 | [Heaps & Priority Queues](docs/14-heaps-and-priority-queues/README.md) | Binary heaps, heapify, heapsort basis, priority queues |

### Part IV — Graphs & Advanced Trees

| # | Lesson | What you'll learn |
|---|--------|-------------------|
| 15 | [Tries](docs/15-tries/README.md) | Prefix trees, insert/search/startsWith, autocomplete |
| 16 | [Segment Trees, Fenwick & Union-Find](docs/16-segment-trees-and-union-find/README.md) | Range queries, Fenwick (BIT), B-trees, disjoint set union |
| 17 | [Graph Representation & Traversal](docs/17-graph-representation-and-traversal/README.md) | Adjacency list/matrix, BFS, DFS, components, cycle detection |
| 18 | [Graph Algorithms](docs/18-graph-algorithms/README.md) | Dijkstra, Bellman-Ford, MST, topological sort, SCC |

### Part V — Algorithms & Techniques

| # | Lesson | What you'll learn |
|---|--------|-------------------|
| 19 | [Sorting Algorithms](docs/19-sorting-algorithms/README.md) | Merge, quick, heap, counting, radix; stability & comparison |
| 20 | [Searching Algorithms](docs/20-searching-algorithms/README.md) | Linear, binary, ternary, interpolation, search on answer |
| 21 | [Backtracking](docs/21-backtracking/README.md) | Recursive search, pruning, subsets, permutations, N-Queens |
| 22 | [Dynamic Programming Foundations](docs/22-dynamic-programming-foundations/README.md) | Memoization, tabulation, state, transitions, the DP recipe |
| 23 | [Classic Dynamic Programming](docs/23-classic-dynamic-programming/README.md) | Knapsack, LIS, LCS, edit distance, coin change, grid DP |
| 24 | [Greedy Algorithms](docs/24-greedy-algorithms/README.md) | Greedy choice, exchange argument, intervals, Huffman coding |
| 25 | [Bit Manipulation](docs/25-bit-manipulation/README.md) | Bitwise operators, masks, subsets, XOR tricks |

### Part VI — Math, Interviews & Reference

| # | Lesson | What you'll learn |
|---|--------|-------------------|
| 26 | [Number Theory](docs/26-number-theory/README.md) | Primes, sieve, GCD/LCM, factorization, fast exponentiation |
| 27 | [Combinatorics & Modular Arithmetic](docs/27-combinatorics-and-modular-arithmetic/README.md) | Modular arithmetic, inverses, nCr, counting techniques |
| 28 | [The Interview Framework](docs/28-interview-framework/README.md) | Clarifying questions, complexity targets, pattern selection |
| 29 | [The Pattern Playbook](docs/29-interview-pattern-playbook/README.md) | The 20+ recurring patterns behind most interview questions |
| 30 | [Cheatsheets & Reference](docs/30-cheatsheets/README.md) | Condensed complexity tables and one-page references |

---

## 🚀 How to use this handbook

1. **New to DSA?** Follow the lessons in order — explanation day, then practice day.
2. **Preparing for interviews?** Skim Part I, then jump to
   [The Interview Framework](docs/28-interview-framework/README.md),
   [The Pattern Playbook](docs/29-interview-pattern-playbook/README.md), and
   [Cheatsheets](docs/30-cheatsheets/README.md).
3. **Need a quick reference?** Use
   [Cheatsheets & Reference](docs/30-cheatsheets/README.md).
4. **Want to practice?** Every lesson has a dedicated `practice.md` page.

### Suggested learning paths

| Path | Order |
|------|-------|
| 🌱 **Absolute beginner** | 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 11 → 17 |
| 💼 **Interview prep** | 02 → 05 → 06 → 07 → 08 → 09 → 10 → 11 → 12 → 17 → 18 → 21 → 22 → 23 → 24 → 28 → 29 |
| ⚡ **Competitive programming** | 02 → 17 → 18 → 23 → 24 → 25 → 26 → 27 → 21 → 16 |
| 🔍 **Reference / revision** | 30 → 29 → any lesson as needed |

---

## 🧭 Conventions used

- **Code:** C++17 (standard library only) unless marked `csharp`.
- **Structure:** each lesson spans two pages — the explanation (`README.md`)
  and the practice (`practice.md`).
- **Diagrams:** [Mermaid](https://mermaid.js.org/) — they render on GitHub automatically.
- **Complexity:** Big-O for time; explicit note when quoting average vs. worst case.
- **Callouts:** `> [!NOTE]`, `> [!TIP]`, `> [!WARNING]` for emphasis.

See [STYLE-GUIDE.md](STYLE-GUIDE.md) for the full conventions.

---

## 🛠️ Running the code

Most snippets are self-contained. To run any full example:

```bash
# C++
g++ -std=c++17 -O2 example.cpp -o example
./example
```

```bash
# C#
dotnet run
```

---

## 🤝 Contributing

Contributions are welcome! Please read [STYLE-GUIDE.md](STYLE-GUIDE.md) first and
open an issue or pull request with your improvements.

1. Fork the repository.
2. Create a branch: `git checkout -b improve/topic-name`.
3. Follow the style guide.
4. Open a pull request.

---

## 📜 License

Released under the MIT License — free to use, share, and adapt.

<div align="center">

**Happy learning! 🌟**

</div>
