# Handbook Style Guide

> This document defines the conventions used across every chapter of the
> **Data Structures & Algorithms Handbook**. Following it keeps the handbook
> consistent, accurate, and pleasant to read on GitHub.

---

## 1. Audience & Voice

- **Audience:** beginners ramping up to advanced learners. Every chapter starts
  with intuition and ends with depth.
- **Voice:** second person ("you"), active, friendly but precise. No fluff.
- **Rule of thumb:** *explain it to a smart friend who has never seen the topic*,
  then add the rigor.

### Progression contract

Each chapter must move through these levels in order:

1. **Intuition** — plain-language explanation, real-world analogy.
2. **Visual** — one or more diagrams before any code.
3. **Definition** — precise terminology and properties.
4. **Implementation** — commented code.
5. **Analysis** — time/space complexity with justification.
6. **Application** — worked examples, patterns, interview relevance.

---

## 2. File & Folder Structure

Every **lesson** lives in its own folder under `docs/` and is split across **two
files** so it can be read (and committed) in stages — one day to *explain* the
topic, one day to *practice* it:

```
  docs/
  07-linked-lists/
    README.md            # the explanation: intuition, diagrams, definitions, code, complexity
    practice.md          # the practice: warm-ups, problems, review, mistakes, takeaways
    images/              # optional: only if a non-Mermaid asset is truly needed
```

- `README.md` is the lesson entry point (all cross-lesson links point here).
- Each file opens with a small nav block linking the lesson's two pages and
  ends with a "Next →" pointer.
- Section numbers restart at 1 in each file; each file has its own Table of
  Contents.
- Folder names are **zero-padded, kebab-case** (`07-linked-lists`).
- One `H1` per file. The `H1` matches the lesson title (`practice.md` adds
  ` — Practice`).
- Relative links only (e.g. `../05-arrays/README.md`).

---

## 3. Markdown Conventions

- **GitHub Flavored Markdown** (tables, task lists, footnotes allowed).
- Use **callouts** for emphasis:

  ```markdown
  > [!NOTE]
  > Extra context that clarifies but isn't critical.

  > [!TIP]
  > A helpful shortcut or memory aid.

  > [!WARNING]
  > A common pitfall or correctness trap.
  ```

- Every chapter opens with a **TL;DR** blockquote:

  ```markdown
  > **TL;DR** — Array indexing is O(1); insertion in the middle is O(n).
  ```

- Every chapter contains a **Table of Contents** with anchor links.
- End every chapter with a **Key Takeaways** bullet list, a **Complexity
  Cheatsheet** table, and a **Practice Problems** section.

---

## 4. Diagrams — Mermaid only

All diagrams use [Mermaid](https://mermaid.js.org/) inside a fenced block:

````markdown
```mermaid
flowchart TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Do thing]
    B -->|No| D[Do other thing]
```
````

**Rules:**

- Use valid **Mermaid v10+** syntax. Prefer `flowchart TD/LR`, `graph`,
  `classDiagram`, `sequenceDiagram`, `stateDiagram-v2`, and `gantt`.
- Keep node labels short. Avoid raw special characters (`(`, `)`, `:`, `#`) inside
  labels unless quoted with `"..."`.
- Add a one-line caption **below** each diagram in italics:
  `*Figure 1 — A singly linked list with three nodes.*`
- Every data-structure chapter must include at least:
  1. A structural diagram (what it looks like).
  2. An operation diagram (how an operation mutates it).

---

## 5. Code Conventions

**Language:** C++ (primary, C++17). Use C# only when it demonstrates a distinct
idea (e.g. .NET `Dictionary`, `SortedSet`, LINQ, or garbage-collected tradeoffs).

### C++ rules

- Target **C++17**. Only the standard library — no external dependencies.
- Full, compilable examples include headers and a `main()`.
- Short snippets may omit `#include`s but must be unambiguous.
- Prefer `using namespace std;` **only** in short snippets. Full examples use
  explicit `std::`.
- Comments explain **why**, not **what**.
- Show both the **class definition** and a **usage example**.
- Never use undefined behavior as a teaching shortcut. Prefer safe code.

Example snippet:

```cpp
// Binary search: array must be sorted. Returns index or -1.
int binarySearch(const std::vector<int>& a, int target) {
    int lo = 0, hi = static_cast<int>(a.size()) - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;  // avoids overflow
        if (a[mid] == target) return mid;
        if (a[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```

### C# rules

- Target modern C# (.NET 6+). Use top-level statements where helpful.
- Clearly label such blocks with a C# fence:

````markdown
```csharp
// C# alternative
var dict = new Dictionary<string, int>();
```
````

---

## 6. Complexity Presentation

Every non-trivial operation gets a row in a complexity table using **Big-O**:

| Operation | Average | Worst | Space |
|-----------|---------|-------|-------|
| Search    | O(1)    | O(n)  | O(1)  |

- State assumptions (sorted? balanced? hashing?).
- Give a one-sentence justification for non-obvious entries.

---

## 7. Worked Examples

- Provide at least **two** worked examples per chapter.
- Format:
  1. **Problem** statement.
  2. **Intuition** (a sentence or two).
  3. **Approach** (steps / diagram).
  4. **C++ solution** (commented).
  5. **Complexity**.
  6. **Edge cases**.

---

## 8. Accuracy Checklist

Before a chapter is considered done:

- [ ] Mermaid blocks are syntactically valid and render.
- [ ] Complexity claims are correct.
- [ ] C++ compiles (mentally traced, standard library only).
- [ ] Internal links resolve.
- [ ] No trailing whitespace; single trailing newline.
- [ ] Terminology matches the rest of the handbook.

---

## 9. Terminology (use these exact terms)

| Concept | Preferred term | Avoid |
|---|---|---|
| Node connections in a graph | edge | link, arc (unless specified) |
| Ordered pair in a tree | child / parent | son / father |
| Hash collision resolution | chaining / open addressing | — |
| Loop invariant | loop invariant | — |
| Big-O classes | O, Θ (Theta), Ω (Omega) | O only where Θ is meant |

*Figure conventions, terms, and structure are frozen. New chapters must comply.*
