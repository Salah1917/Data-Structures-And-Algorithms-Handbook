# Greedy Algorithms

> **Lesson 24 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — A greedy algorithm builds a solution step by step, always taking the
> choice that looks best *right now* and never undoing it. It is fast and simple,
> but only correct when the problem has the **greedy-choice property** and
> **optimal substructure** — otherwise it silently returns the wrong answer.

## Table of Contents

- [1. Intuition](#1-intuition)
- [2. Visual Model](#2-visual-model)
- [3. Formal Definition](#3-formal-definition)
- [4. When Greedy Fails](#4-when-greedy-fails)
- [5. Greedy vs Dynamic Programming](#5-greedy-vs-dynamic-programming)
- [6. Core Greedy Algorithms](#6-core-greedy-algorithms)
- [7. Implementation (C++)](#7-implementation-c)
- [8. Complexity Analysis](#8-complexity-analysis)

---

## 1. Intuition

You are at a cash register and must give `30` back with as few notes as possible.
The drawer holds `20`, `10`, `5`, and `1`. Most people do this without thinking:
grab a `20`, then a `10`, done — two notes. Nobody sits down to search all
combinations.

That reflex — **take the biggest thing that still fits, repeat** — is a greedy
algorithm. It works because each locally best move committed us to a globally
best answer.

Now imagine the drawer only has `25`, `10`, and `1`. Giving `30` the greedy way
grabs `25` then five `1`s = **6 coins**, but the optimal answer is three `10`s.
The same instinct that felt obviously right is now wrong. Greedy is not a
property of *you*; it is a property of the *problem*, and it must be proven.

> [!NOTE]
> Greedy is a trade-off: we give up the ability to **reconsider**. In exchange we
> get an algorithm that is usually a single sort plus one pass — O(n log n) or
> O(n) — with O(1) extra space.

## 2. Visual Model

The first question for any optimization problem is always *greedy or DP?* The
decision tree below is the mental checklist you should run before writing a line
of code.

```mermaid
flowchart TD
    A["Optimization problem"] --> B{"Can I commit to a locally best choice and never regret it?"}
    B -->|"Yes - provable"| C["Greedy: sort + one pass"]
    B -->|"No / unsure"| D{"Do choices overlap with shared subproblems?"}
    D -->|"Yes"| E["Dynamic Programming"]
    D -->|"Choice affects future constraints but no overlap"| F["Backtracking or greedy with proof"]
    C --> G["Prove via exchange argument or greedy-stays-ahead"]
    G --> H{"Proof holds?"}
    H -->|"Yes"| I["Ship greedy - O(n log n)"]
    H -->|"No"| E
```

*Figure 1 — A decision tree for choosing greedy versus dynamic programming.*

A greedy run traces a path that always descends toward the nearest improvement.
When the landscape has **multiple** valleys, that short-sighted descent can strand
you in a local optimum.

```mermaid
flowchart LR
    START["Start"] --> A["Local best step"]
    A --> B["Another local best step"]
    B --> LOCAL["Local optimum (wrong global answer)"]
    B -.->|"optimal path bends away"| C["Step that looks worse now"]
    C --> GLOBAL["Global optimum"]
```

*Figure 2 — Greedy commits to the steepest local move; sometimes the global
optimum requires first taking a step that looks worse.*

## 3. Formal Definition

An optimization problem is greedy-solvable when it has **two** properties.

| Property | Meaning |
|----------|---------|
| **Greedy-choice property** | A globally optimal solution can be reached by making a locally optimal (greedy) choice, without reconsidering it. |
| **Optimal substructure** | An optimal solution to the whole problem contains optimal solutions to its subproblems. |

Two proof techniques establish the greedy-choice property. Every serious greedy
solution uses one of them.

### 3.1 Exchange argument

Take any optimal solution `O`. Swap in the greedy choice `g` for whatever `O`
used first. Show the result is **still optimal** (never worse). By induction, some
optimal solution agrees with greedy at every step — so greedy is optimal.

```mermaid
flowchart TD
    O["Optimal solution O"] --> PICK["O's first choice = x"]
    PICK --> SWAP["Exchange: replace x with greedy choice g"]
    SWAP --> CHECK{"Is swapped solution still feasible and no worse?"}
    CHECK -->|"Yes, by the exchange lemma"| INDUCE["Induct: greedy matches some optimal solution everywhere"]
    INDUCE --> DONE["Greedy is optimal"]
    CHECK -->|"No"| BROKEN["Greedy fails for this problem"]
```

*Figure 3 — The exchange argument: safely trading an optimal choice for the greedy one.*

### 3.2 Greedy-stays-ahead

Define a progress measure after `k` greedy decisions and prove it is always at
least as good as after `k` decisions of *any* algorithm. Induction on `k` shows
greedy never falls behind, so at the end it is optimal. This is the standard proof
for interval scheduling.

> [!TIP]
> You do not need to find the *exact* optimal solution to prove greedy works —
> you only need to show **some** optimal solution shares greedy's first choice.

## 4. When Greedy Fails

The classic trap is coin change with arbitrary denominations. With
`coins = {1, 3, 4}` and `target = 6`:

- Greedy (largest first): `4 + 1 + 1` = **3 coins**.
- Optimal: `3 + 3` = **2 coins**.

Any system where greedily taking the largest coin is always optimal is called
**canonical**. Most real currencies are canonical; contrived ones are not. To be
safe you must either prove canonicity or fall back to
[dynamic programming](../23-classic-dynamic-programming/README.md).

```mermaid
flowchart LR
    subgraph Greedy["Greedy with 1, 3, 4"]
        direction LR
        G0["target 6"] --> G1["take 4"] --> G2["take 1"] --> G3["take 1"] --> G4["3 coins"]
    end
    subgraph Optimal
        direction LR
        O0["target 6"] --> O1["take 3"] --> O2["take 3"] --> O3["2 coins"]
    end
```

*Figure 4 — For `{1, 3, 4}`, greedy overshoots the optimum: 3 coins versus 2.*

Other notorious counterexamples:

- **0/1 knapsack** — greedy by value/weight ratio fails; DP is required (see
  [Lesson 23](../23-classic-dynamic-programming/README.md)).
- **Longest path in a graph** — greedy longest-first can miss the true longest
  path; the problem is NP-hard in general.
- **Set cover** — greedy gives a `ln n` approximation, not an optimum.

> [!WARNING]
> Never assume greedy works because it produces *a* valid answer. Verify with a
> brute-force check on small random inputs, then prove it with an exchange
> argument.

## 5. Greedy vs Dynamic Programming

Both build a solution from subproblem decisions. The difference is whether a
choice needs revisiting.

| Aspect | Greedy | Dynamic Programming |
|--------|--------|---------------------|
| Decision | Commit once, never revisit | Consider all options, keep best |
| Correctness | Needs greedy-choice proof | Always correct if substructure holds |
| State | Usually none beyond a counter | Explicit table / memo of subproblems |
| Time | O(n log n) or O(n) typically | Often O(n·W), O(n²), etc. |
| Space | O(1) auxiliary | O(n) or O(n·W) |
| Example | Fractional knapsack | 0/1 knapsack |

**Fractional knapsack** is the clean divider. You may take *fractions* of an item,
so filling the highest value-per-weight item first can never hurt — greedy is
optimal. In **0/1 knapsack** you must take an item whole, and taking the best
ratio can block a better combination — so you need DP.

> [!TIP]
> If you can sort by some key and then sweep once, and you can argue that skipping
> a "worse" element never helps, it is greedy. If decisions interact through a
> capacity or budget, it is probably DP.

## 6. Core Greedy Algorithms

### 6.1 Activity selection / interval scheduling

**Goal:** pick the maximum number of non-overlapping intervals. **Greedy key:**
sort by **earliest finish time**, then take every interval that starts at or after
the last chosen finish.

```mermaid
gantt
    title Activity Selection - earliest finish first
    dateFormat YYYY-MM-DD
    axisFormat %d
    section Selected
    A 1-4 :done, a1, 2024-01-01, 3d
    C 5-7 :done, c1, 2024-01-05, 2d
    E 8-9 :done, e1, 2024-01-08, 1d
    section Rejected
    B 3-5 overlaps :crit, b1, 2024-01-03, 2d
    D 6-8 overlaps :crit, d1, 2024-01-06, 2d
```

*Figure 5 — Sorting by finish time and greedily accepting compatible intervals
yields the maximum count.*

### 6.2 Interval merging

**Goal:** collapse overlapping intervals into disjoint unions. **Greedy key:**
sort by **start**, then extend the current merged interval while the next one
overlaps.

### 6.3 Interval point coverage

**Goal:** stab every interval with the fewest points. **Greedy key:** sort by
**finish time**; place a point at the finish of the first uncovered interval and
skip every interval it covers.

### 6.4 Fractional knapsack

**Greedy key:** sort by **value/weight ratio** descending; fill the bag, splitting
the last item if needed.

### 6.5 Huffman coding

**Goal:** assign shortest binary codes to the most frequent characters. **Greedy
key:** repeatedly merge the **two least frequent** nodes using a min-heap. This
builds a tree whose weighted path length is minimal.

```mermaid
flowchart TD
    subgraph Leaves["Leaves (char: freq)"]
        A["a: 5"]
        B["b: 9"]
        C["c: 12"]
        D["d: 13"]
        E["e: 16"]
        F["f: 45"]
    end
    B --> M1["merge b+e = 25"]
    E --> M1
    C --> M2["merge c+d = 25"]
    D --> M2
    A --> M3["merge a+25 = 30"]
    M1 --> M3
    M3 --> ROOT["merge 30+25 = 55"]
    M2 --> ROOT
    ROOT --> TOP["merge 55+45 = 100 (root)"]
    F --> TOP
```

*Figure 6 — Huffman construction: always merge the two smallest-frequency nodes.*

### 6.6 Minimum coins (canonical systems)

**Greedy key:** take the largest denomination that fits, repeat. Correct only for
canonical systems; otherwise use DP (see §4).

### 6.7 Jump game I and II

- **Jump Game I (can it be reached?):** sweep left to right, track the farthest
  reachable index; if you ever reach an index beyond `farthest`, return `false`.
- **Jump Game II (fewest jumps):** implicit BFS. Extend the current jump's
  window; when you reach its end, increment the count and set the new boundary to
  the farthest index seen.

```mermaid
flowchart LR
    I0["idx 0<br/>reach 2"] --> I1["idx 1"]
    I1 --> I2["idx 2<br/>reach 5"]
    I2 --> I3["idx 3"]
    I3 --> I4["idx 4"]
    I4 --> END["idx 5 = end"]
    subgraph J1["Jump 1 window"]
        direction LR
        I0 --> I2
    end
    subgraph J2["Jump 2 window"]
        direction LR
        I3 --> END
    end
```

*Figure 7 — Jump Game II as layered BFS: each jump expands the reachable window.*

### 6.8 Gas station

**Greedy key:** if the total gas covers the total cost, a unique start exists.
Track the running tank; whenever it goes negative, the start must be after the
current station.

### 6.9 Task scheduling / minimum platforms

**Goal:** find the peak number of overlapping activities (platforms, meeting
rooms). **Greedy key:** sort arrivals and departures, then sweep with a counter,
incrementing on arrival and decrementing on departure.

### 6.10 Assign cookies

**Greedy key:** sort both children's greed and cookie sizes; give the smallest
cookie that satisfies the least greedy remaining child.

### 6.11 Two-city scheduling

**Goal:** send `n` people to city A or B, half each, minimizing total cost. **Greedy
key:** sort by the **difference** `costA − costB` and assign the cheapest half to
A, the rest to B.

### 6.12 Sorting as a greedy pre-step

Almost every greedy algorithm above begins with a sort. The sort is not busywork:
it *establishes the order in which "best local choice" is well-defined*. Choosing
the wrong key (`start` instead of `finish`, ratio instead of value) is the single
most common greedy bug.

## 7. Implementation (C++)

A compact, compilable program covering activity selection, fractional knapsack,
and jump game II.

```cpp
#include <bits/stdc++.h>
using namespace std;

// Activity selection: max count of non-overlapping intervals.
int maxActivities(vector<pair<int,int>> iv) {      // (start, finish)
    sort(iv.begin(), iv.end(),
         [](const auto& a, const auto& b) { return a.second < b.second; });
    int count = 0, lastFinish = INT_MIN;
    for (const auto& [start, finish] : iv) {
        if (start >= lastFinish) {                  // compatible with last pick
            ++count;
            lastFinish = finish;
        }
    }
    return count;
}

// Fractional knapsack: items are (value, weight); may take fractions.
double fractionalKnapsack(int cap, vector<pair<int,int>> items) {
    sort(items.begin(), items.end(), [](const auto& a, const auto& b) {
        return (double)a.first / a.second > (double)b.first / b.second; // by ratio
    });
    double total = 0.0;
    for (const auto& [value, weight] : items) {
        if (cap >= weight) { total += value; cap -= weight; }
        else { total += value * (double)cap / weight; break; }        // take fraction
    }
    return total;
}

// Jump Game II: minimum jumps to reach the last index (assumes reachable).
int jump(vector<int>& nums) {
    int n = nums.size(), jumps = 0, curEnd = 0, farthest = 0;
    for (int i = 0; i < n - 1; ++i) {
        farthest = max(farthest, i + nums[i]);
        if (i == curEnd) { jumps++; curEnd = farthest; }  // close current window
    }
    return jumps;
}

int main() {
    cout << maxActivities({{1,4},{3,5},{0,6},{5,7},{3,9},{5,9},{6,10},{8,11},{8,12},{2,14},{12,16}}) << "\n";
    cout << fractionalKnapsack(50, {{60,10},{100,20},{120,30}}) << "\n";
    vector<int> a = {2,3,1,1,4};
    cout << jump(a) << "\n";
    return 0;
}
```

A brief C# illustration of the same "sort then sweep" shape with LINQ:

```csharp
// Activity selection in C#: sort by finish, sweep greedily.
using System;
using System.Linq;

var iv = new[] { (1,4), (3,5), (5,7), (8,9), (3,9) };
int count = 0, lastFinish = int.MinValue;
foreach (var (start, finish) in iv.OrderBy(x => x.Item2)) {
    if (start >= lastFinish) { count++; lastFinish = finish; }
}
Console.WriteLine(count);
```

## 8. Complexity Analysis

Greedy algorithms are almost always **dominated by the sort**. A single sweep is
O(n); the sort is O(n log n). Space is O(1) auxiliary unless a heap or output
structure is involved.

| Algorithm | Sort key | Sort | Sweep | Total time | Space |
|-----------|----------|------|-------|-----------|-------|
| Activity selection | finish time | O(n log n) | O(n) | O(n log n) | O(1) |
| Interval merging | start | O(n log n) | O(n) | O(n log n) | O(n) output |
| Interval point coverage | finish time | O(n log n) | O(n) | O(n log n) | O(1) |
| Fractional knapsack | value/weight | O(n log n) | O(n) | O(n log n) | O(1) |
| Huffman coding | min-heap ops | — | O(n log n) | O(n log n) | O(n) |
| Minimum coins (canonical) | denomination | O(n log n) | O(n) | O(n log n) | O(1) |
| Jump Game I | none | — | O(n) | O(n) | O(1) |
| Jump Game II | none | — | O(n) | O(n) | O(1) |
| Gas station | none | — | O(n) | O(n) | O(1) |
| Min platforms | both arrays | O(n log n) | O(n) | O(n log n) | O(1) |
| Assign cookies | both arrays | O(n log n) | O(n) | O(n log n) | O(1) |
| Two-city scheduling | cost difference | O(n log n) | O(n) | O(n log n) | O(1) |

**Why Huffman is O(n log n):** there are `n − 1` merges; each does two `pop` and
one `push` on a binary heap, each O(log n). Building codes with a DFS adds O(n).

---

> **Next:** [Practice — Greedy Algorithms](practice.md)
