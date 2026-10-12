# <Lesson Title>

> **TL;DR** — One or two sentences capturing the single most important idea.

<!--
LESSON TEMPLATE (two-file layout)
=================================
Each lesson of the 60-day course lives in docs/<NN>-<kebab-name>/ and is split
into TWO files — one day to *explain* the topic, one day to *practice* it:

  * README.md    — the explanation (this file's first skeleton):
                   intuition, diagrams, definitions, code, complexity
  * practice.md  — the practice:
                   warm-ups, exercises, review, mistakes, takeaways, problems

Rules (see /STYLE-GUIDE.md for full detail):
  * GitHub Flavored Markdown, Mermaid diagrams only, C++ (C++17) primary.
  * Keep the section order: explanation -> practice.
  * Every diagram gets an italic caption beneath it.
  * Section numbers restart at 1 in each file, with its own Table of Contents.
  * One H1 per file; practice.md adds " — Practice".
  * End practice.md with Key Takeaways, a Complexity Cheatsheet, and Practice Problems.
-->

---

## File 1 of 2 — `README.md` (explanation)

```markdown
# <Lesson Title>

> **Lesson NN of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — ...

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definition](#3-formal-definition)
- [4. Core Operations](#4-core-operations)

## 1. Intuition

Plain-language explanation. Real-world analogy. **No code yet.**

## 2. Visual Model

```mermaid
flowchart LR
    A["element 1"] --> B["element 2"] --> C["element 3"]
```

*Figure 1 — Caption describing the structure.*

## 3. Formal Definition

Precise definitions of the vocabulary and the important properties/invariants.

## 4. Core Operations

| Operation | Description | Average | Worst |
|-----------|-------------|---------|-------|
| ...       | ...         | O(1)    | O(n)  |

---

> **Next:** [Practice — <Lesson Title>](practice.md)
```

## File 2 of 2 — `practice.md` (practice)

```markdown
# <Lesson Title> — Practice

> **Lesson NN of 30** — [Explanation ←](README.md) · **Practice**

## Table of Contents

- [1. Warm-Up Questions](#1-warm-up-questions)
- [2. Guided Exercises](#2-guided-exercises)
- [3. Common Mistakes](#3-common-mistakes)
- [4. Key Takeaways](#4-key-takeaways)
- [5. Complexity Cheatsheet](#5-complexity-cheatsheet)
- [6. Practice Problems](#6-practice-problems)

## 1. Warm-Up Questions

- **Q.** ... **A.** ...

## 2. Guided Exercises

1. **Problem:** ...
2. **Approach:** ...
3. **Solution:** ...

## 3. Common Mistakes

> [!WARNING]
> Off-by-one errors at boundaries are the most frequent bug here.

## 4. Key Takeaways

- Bullet 1.

## 5. Complexity Cheatsheet

| Operation | Time | Space |
|-----------|------|-------|
| ...       | ...  | ...   |

## 6. Practice Problems

| # | Problem | Difficulty | Focus |
|---|---------|-----------|-------|
| 1 | ...     | Easy      | ...   |

---

> **Next:** [Lesson NN+1 — <Next Title>](../NN-next/README.md)
```
