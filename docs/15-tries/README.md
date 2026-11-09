# Tries

> **Lesson 15 of 30** — **Explanation** · [Practice →](practice.md)

> **TL;DR** — A **trie** (prefix tree) stores strings character by character down
> a path from the root, so a shared prefix is shared *physically*. `insert`,
> `search`, and `startsWith` each run in O(m) for a query of length `m`, and the
> trie is the go-to structure for autocomplete, spell check, and every *prefix*
> problem.

## Table of Contents

- [Intuition](#intuition)
- [Visual Model](#visual-model)
- [Formal Definition](#formal-definition)
- [Trie: Core Operations](#trie-core-operations)
- [Trie Implementation (C++)](#trie-implementation-c)
- [Trie Applications](#trie-applications)
- [Compressed Tries and Radix Trees](#compressed-tries-and-radix-trees)
- [Worked Example: Word Search II](#worked-example-word-search-ii)
- [Complexity](#complexity)
- [Further Reading](#further-reading)

---

## Intuition

A hash table answers *"is this exact key present?"* — but throw it a **prefix**
and it is useless. There is no cheap way to ask *"which stored words begin with
`cat`?"* A **trie** (say "try", from re**trie**val) stores strings **character by
character down a path from the root**, so a shared prefix is shared *physically*.
That single design choice makes prefix questions trivial and powers autocomplete,
spell check, and IP routing.

## Visual Model

Consider the set of words **`{cat, car, dog}`**. Notice that `cat` and `car`
share the prefix `ca`, so the trie stores `c → a` only once.

```mermaid
flowchart TD
    R(("root"))
    R --> Nc["c"]
    R --> Nd["d"]
    Nc --> Na["a"]
    Na --> Nt["t"]
    Na --> Nr["r"]
    Nt --> NtEnd["*"]
    Nr --> NrEnd["*"]
    Nd --> No["o"]
    No --> Ng["g"]
    Ng --> NgEnd["*"]
```

*Figure 1 — A trie for `{cat, car, dog}`; `"*"` marks a node where a stored word ends.*

Inserting a word is a single root-to-node walk. Inserting `car` into an existing
trie of `{cat, do}` reuses the `c → a` path and only creates what is missing:

```mermaid
flowchart LR
    S1["Start at root"] --> S2["Follow 'c' (exists)"]
    S2 --> S3["Follow 'a' (exists)"]
    S3 --> S4["Create 'r'"]
    S4 --> S5["Set isEnd = true on 'r'"]
```

*Figure 2 — Inserting `car`: walk one child per character, then flag the terminal node.*

## Formal Definition

| Term | Meaning |
|------|---------|
| **Trie (prefix tree)** | A rooted tree where each edge is labeled with a character and each root-to-node path spells a **prefix** of one or more stored strings. |
| **`isEnd` flag** | A boolean on a node meaning "a stored word ends exactly here." |
| **Alphabet Σ** | The set of characters; size `Σ`. |

**Invariant.** In a trie, every stored word corresponds to exactly one node with
`isEnd = true`.

## Trie: Core Operations

- **`insert(word)`** — start at the root; for each character, follow the child
  labeled with it, creating the child if absent; mark the final node `isEnd`.
- **`search(word)`** — walk the same path; return `true` only if every character
  exists **and** the final node has `isEnd = true`.
- **`startsWith(prefix)`** — walk the same path; return `true` if the path exists,
  **ignoring** `isEnd`. This is the entire trick behind prefix queries.

| Operation | Description | Time | Space |
|-----------|-------------|------|-------|
| `insert(word)` | Add `word` to the trie | O(m) | O(m) new nodes worst case |
| `search(word)` | Exact-word membership | O(m) | O(1) |
| `startsWith(prefix)` | Any stored word has this prefix? | O(m) | O(1) |
| Build all `n` words of total length `N` | Insert everything | O(N) | O(N·Σ) with arrays, O(N) with maps |

*`m` is the length of the query string; `N` is the total number of characters stored.*

## Trie Implementation (C++)

```cpp
#include <array>
#include <iostream>
#include <string>

class Trie {
public:
    Trie() : root_(new Node()) {}
    ~Trie() { freeSubtree(root_); }

    // Insert a lowercase a-z word. O(m).
    void insert(const std::string& word) {
        Node* cur = root_;
        for (char ch : word) {
            int idx = ch - 'a';
            if (cur->children[idx] == nullptr) {
                cur->children[idx] = new Node();
            }
            cur = cur->children[idx];
        }
        cur->isEnd = true;                 // mark terminal node
    }

    // Exact-word lookup: path must exist AND end with isEnd. O(m).
    bool search(const std::string& word) const {
        const Node* node = walk(word);
        return node != nullptr && node->isEnd;
    }

    // Prefix lookup: path must exist; isEnd is irrelevant. O(m).
    bool startsWith(const std::string& prefix) const {
        return walk(prefix) != nullptr;
    }

private:
    struct Node {
        std::array<Node*, 26> children{};  // fixed alphabet: fast, memory-heavy
        bool isEnd = false;
    };

    Node* root_;

    const Node* walk(const std::string& s) const {
        const Node* cur = root_;
        for (char ch : s) {
            int idx = ch - 'a';
            if (cur->children[idx] == nullptr) return nullptr;
            cur = cur->children[idx];
        }
        return cur;
    }

    static void freeSubtree(Node* node) {
        if (node == nullptr) return;
        for (Node* child : node->children) freeSubtree(child);
        delete node;
    }
};

int main() {
    Trie trie;
    for (const std::string& w : {"cat", "car", "dog"}) trie.insert(w);

    std::cout << std::boolalpha;
    std::cout << "search(\"car\")      -> " << trie.search("car") << "\n";      // true
    std::cout << "search(\"ca\")       -> " << trie.search("ca") << "\n";       // false (no word "ca")
    std::cout << "startsWith(\"ca\")   -> " << trie.startsWith("ca") << "\n";   // true
    std::cout << "startsWith(\"do\")   -> " << trie.startsWith("do") << "\n";   // true
    std::cout << "search(\"doge\")     -> " << trie.search("doge") << "\n";     // false
    return 0;
}
```

**Node design tradeoff:** an array `children[26]` gives O(1) child lookup but
allocates 26 pointers (~208 bytes on 64-bit) per node even for sparse branches.
A `std::map<char, Node*>` (or `std::unordered_map`) uses memory proportional to
the **actual** branching factor but costs O(log Σ) per step. Use an array for
dense lowercase alphabets, a map for Unicode or sparse keys.

A C# version shows the same idea with `Dictionary`, which makes the sparse-alphabet tradeoff literal:

```csharp
class TrieNode {
    public Dictionary<char, TrieNode> Children = new();
    public bool IsEnd = false;
}

class Trie {
    private readonly TrieNode root = new();
    public void Insert(string word) {
        var cur = root;
        foreach (char ch in word) {
            if (!cur.Children.TryGetValue(ch, out var next)) {
                next = new TrieNode();
                cur.Children[ch] = next;
            }
            cur = next;
        }
        cur.IsEnd = true;
    }
}
```

## Trie Applications

- **Autocomplete / typeahead** — `startsWith(prefix)` finds the prefix node; a
  DFS from there lists every completion. Storing a frequency or top-k list per
  node ranks suggestions.
- **Spell check** — walk the query; if you fall off the trie, you know the exact
  mismatch position, which makes edit-distance suggestions cheap.
- **Word Search II** — combine a trie of the dictionary with a grid DFS so that
  you prune the moment the current path stops being a prefix (see the worked example below).
- **Longest common prefix** — insert all strings, then walk down while every node
  has exactly one child and no `isEnd`; the depth you reach is the LCP.
- **IP routing (tries on bits)** — a *binary* trie over address bits supports
  **longest-prefix match** for routing tables; each edge is a 0/1 bit.
- **Word dictionaries / T9** — map digit sequences to candidate words.

> [!TIP]
> A trie answers "is `xyz` a prefix of anything?" in O(m). Any time a problem says
> *prefix*, *dictionary*, or *autocomplete*, reach for a trie before a hash set.

## Compressed Tries and Radix Trees

A plain trie wastes nodes on long single-child chains (e.g. `a → p → p → l → e`).
A **radix tree** (compressed trie / Patricia trie) merges every maximal
non-branching chain into one edge labeled with a **substring** rather than a
single character. The result has at most one leaf per stored key and fewer
internal nodes overall.

- **Fewer nodes** → less memory and fewer cache misses.
- **Edges carry strings**, so comparisons and splits operate on substrings.
- Used in **IP routing (LC-trie)**, **radix sort-adjacent structures**, and
  databases. A B-tree's leaf pages are, conceptually, another way to pack keys
  densely for storage.

The cost is implementation complexity: insert may need to **split an edge** when
a new key diverges in the middle of an existing label. For most interview
problems the plain trie is enough; know that radix trees exist and *why*.

## Worked Example: Word Search II

1. **Problem:** Given an `m × n` board of lowercase letters and a list of words,
   return all words that can be formed by walking adjacent cells (up/down/
   left/right) without reusing a cell. (Classic LeetCode 212.)
2. **Intuition:** Searching each word separately is `O(words · m·n · 4^L)`. By
   putting **all words into a trie**, one grid DFS can advance all patterns at
   once, and it **prunes** as soon as the current path is no longer a prefix.
3. **Approach:**
   - Insert every word into a trie.
   - For each cell, DFS; at each step move to the trie child for the board
     character.
   - If no child exists, stop (prune). If `isEnd`, record the word and clear
     `isEnd` to avoid duplicates.
   - Mark cells visited/unvisited on the way down/up.
4. **Solution:**
   ```cpp
   #include <iostream>
   #include <string>
   #include <unordered_set>
   #include <vector>

   struct TrieNode {
       TrieNode* kids[26] = {};
       std::string word;          // non-empty exactly at terminal nodes
   };

   void dfs(std::vector<std::vector<char>>& board, int r, int c,
            TrieNode* node, std::unordered_set<std::string>& found) {
       char ch = board[r][c];
       if (ch == '#' || node->kids[ch - 'a'] == nullptr) return;
       node = node->kids[ch - 'a'];
       if (!node->word.empty()) { found.insert(node->word); node->word.clear(); }
       board[r][c] = '#';         // mark visited
       static const int dr[] = {-1, 1, 0, 0}, dc[] = {0, 0, -1, 1};
       for (int d = 0; d < 4; ++d) {
           int nr = r + dr[d], nc = c + dc[d];
           if (nr >= 0 && nr < (int)board.size()
               && nc >= 0 && nc < (int)board[0].size())
               dfs(board, nr, nc, node, found);
       }
       board[r][c] = ch;          // restore (backtrack)
   }

   std::vector<std::string> findWords(std::vector<std::vector<char>> board,
                                      const std::vector<std::string>& words) {
       TrieNode* root = new TrieNode();
       for (const auto& w : words) {
           TrieNode* cur = root;
           for (char ch : w) {
               if (!cur->kids[ch - 'a']) cur->kids[ch - 'a'] = new TrieNode();
               cur = cur->kids[ch - 'a'];
           }
           cur->word = w;
       }
       std::unordered_set<std::string> found;
       for (int r = 0; r < (int)board.size(); ++r)
           for (int c = 0; c < (int)board[0].size(); ++c)
               dfs(board, r, c, root, found);
       return std::vector<std::string>(found.begin(), found.end());
   }
   ```
5. **Complexity:** Let `L` be the max word length and `N` the number of cells.
   Building the trie is O(total letters). The DFS is bounded by O(N · 4^L) worst
   case, but the trie pruning makes the practical cost close to O(N · L). Space is
   O(total letters) for the trie plus O(L) recursion depth.
6. **Edge cases:** a word longer than the cell count is unreachable; duplicates in
   `words` (clearing `word` prevents re-recording); a single-letter board; boards
   where the same word is reachable by multiple paths (the set dedupes).

## Complexity

| Structure | Operation | Time | Space |
|-----------|-----------|------|-------|
| Trie | `insert` / `search` / `startsWith` | O(m) | O(N · Σ) worst (arrays) |

## Further Reading

- [Wikipedia — Trie](https://en.wikipedia.org/wiki/Trie).
- Sedgewick & Wayne, *Algorithms*, Chapter 5.2 (Tries).

---

> **Next:** [Practice — Tries](practice.md)
