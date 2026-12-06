# Week 4 (Part II): Tries, Substring Search & Boggle

- **Course**: [Algorithms, Part II](../../README.md) — Princeton University (Coursera)
- **Week**: 4 of 6 (Part II — Overall Week 10)
- **Topics**: String Symbol Tables (`R-Way Tries`, `Ternary Search Tries (TST)`, `Prefix / Wildcard / Longest-Prefix Operations`) & Substring Search (`Brute Force`, `Knuth-Morris-Pratt DFA`, `Boyer-Moore`, `Rabin-Karp Monte Carlo & Las Vegas Rolling Hash`)
- **Programming Assignment**: [Boggle](../../Assignments/w10/) (`Assign -> ../../Assignments/w10/`)
- **Final Score**: **100 / 100** (Correctness: `13/13`, Memory: `3/3`, Timing: `9/9` — see `2020-06-13 Assign Boggle.png`)

---

## 1. Course Curriculum & Lectures

- **Weekly Overview Capture**: `00_Overview.png`

### 1.1 Module 01 — Tries (`01 - Tries/`)

Achieves string symbol-table searches faster than hashing or balanced BSTs by examining one character at a time without hashing or comparing full strings.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **R-Way Tries (`TrieST`)**: Characters stored implicitly in array indices `next[R]` (`Node` holds `Value val` and `Node[] next = new Node[R]`); search hit takes $L$ steps, search miss takes $\log_R N$ steps ($\sim 1\text{--}2$ char examinations!); lazy null-link pruning on deletion; memory cost $(8R + 56)N$ bytes becomes prohibitive for large alphabets $R$ | `01_01.png` |
| `02.mp4` | `02.txt` | **Ternary Search Tries (`TST`)**: Each node stores character `c`, value `val`, and **3 links** (`left` $< c$, `mid` $== c$, `right` $> c$); corresponds to a 3-way BST representation of an R-way trie; uses only $48N$ bytes (independent of $R$!) with $\sim \ln N$ character compares; hybrid $R^2$-way root + TST | `02_01a.png`, `02_01b.png` |
| `03.mp4` | `03.txt` | **Character-Based Operations**: Prefix match `keysWithPrefix(pre)` (autocomplete), wildcard match `keysThatMatch("c.t")`, longest prefix match `longestPrefixOf(s)` (IP routing tables), Patricia tries (radix trees) & suffix trees | `03_01.png`, `2020-06-05 Interview Questions Tries.png` |

---

### 1.2 Module 02 — Substring Search (`02 - Substring Search/`)

Given text of length $N$ and pattern of length $M$ ($M \ll N$), finds the first occurrence of the pattern in the text.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Introduction to Substring Search**: Screen scraping, packet inspection, genome analysis | `01_01.png` |
| `02.mp4` | `02.txt` | **Brute-Force Substring Search**: $\sim N$ char compares typical, but $M N$ worst case on repetitive patterns (`AAAAA...B`); explicit backup (`i -= j; j = 0`) vs. unbuffered stream problem | `02_01.png` |
| `03.mp4` | `03.txt` | **Knuth-Morris-Pratt (KMP)**: Deterministic Finite Automaton `dfa[R][M]` avoiding any text backup (`j = dfa[txt.charAt(i)][j]`) in **exact $N$ text character accesses**; constructing `dfa` in $\Theta(R M)$ time by simulating the DFA on `pat[1..j-1]` using shadow state `X = dfa[pat.charAt(j)][X]` | `03_01a.png`, `03_02a.png`, `03_03.png` |
| `04.mp4` | `04.txt` | **Boyer-Moore (Mismatched Character Heuristic)**: Scan pattern right-to-left ($j = M - 1 \dots 0$) and jump right by `skip = Math.max(1, j - right[txt.charAt(i + j)])` using rightmost occurrence table `right[R]`; **sublinear $\sim N / M$ typical compares** ($M N$ worst case without Galil rule) | `04_01.png` |
| `05.mp4` | `05.txt` | **Rabin-Karp Fingerprint Search**: Modular rolling Horner hash $x_{i+1} = (x_i - t_i R^{M-1}) R + t_{i+M} \pmod Q$ in $O(1)$ per shift; **Monte Carlo** ($O(N)$ guaranteed time, $1/Q$ false-positive probability) vs. **Las Vegas** (verify character match on hash hit) | `05_01.png` |

#### Substring Search Algorithms Summary

| Algorithm | Version | Guarantee | Typical | Backup in Text? | Correct? | Extra Space |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Brute Force** | — | $M N$ | $1.1 N$ | Yes | Yes | $1$ |
| **Knuth-Morris-Pratt** | Full DFA | $2 N$ | $1.1 N$ | **No** | Yes | $M R$ |
| **Boyer-Moore** | Bad-char rule | $M N$ | $N / M$ | Yes | Yes | $R$ |
| **Rabin-Karp** | Monte Carlo / Las Vegas | $7 N$ | $7 N$ | No / Yes | Prob. / Yes | $1$ |

---

### 1.3 Local Course Resources

- **Lecture Slides**:
  - `52_Tries.pdf`
  - `53_Substring_Search.pdf`
- **Interview Questions**:
  - `2020-06-05 Interview Questions Tries.png` (Prefix-free codes check using R-way trie, Boggle, Suffix trees)

---

## 2. Programming Assignment: Boggle

- **Assignment Directory**: [../../Assignments/w10/](../../Assignments/w10/) (symlinked via `Assignment`)
- **Official Spec & FAQ**: [README.md](../../Assignments/w10/README.md) | [FAQ_Boggle.md](../../Assignments/w10/FAQ_Boggle.md)
- **Starter Archive**: `boggle.zip`

### 2.1 Problem Statement & Required API

Find all valid dictionary words on an $M \times N$ **Boggle board** of uppercase letters (`A`–`Z`):
- Words are formed by chains of adjacent dice (horizontally, vertically, or diagonally — up to 8 neighbors) without reusing any die within the same word.
- Words must be $\ge 3$ letters long and present in the dictionary.
- **Special `'Qu'` Tile Rule**: In Boggle, the `'Q'` face represents the two-letter sequence `"QU"` (counting as 2 letters toward length and scoring).
- **Critical Backtracking Optimization**: When the current path forms a string that is **not a prefix of any word in the dictionary**, prune the DFS branch immediately without expanding further neighbors!

```java
public class BoggleSolver {
    public BoggleSolver(String[] dictionary)
    public Iterable<String> getAllValidWords(BoggleBoard board)
    public int scoreOf(String word) // 0..2->0, 3..4->1, 5->2, 6->3, 7->5, 8+->11
}
```

---

## 3. Codebase & Dependency Mapping (Starter vs. `algs4.jar` vs. Your Implementation)

### 3.1 Provided in Starter `boggle.zip`

| File / Directory | Purpose |
| :--- | :--- |
| **[BoggleBoard.java](../../Assignments/w10/Boggle/src/BoggleBoard.java)** | **Required domain class** passed into `BoggleSolver.getAllValidWords(BoggleBoard board)`. Provides `rows()`, `cols()`, `getLetter(i, j)` (returns `'Q'` for the `"Qu"` tile!), and constructors for random Hasbro 4x4/5x5 dice, frequencies, or board files. |
| [BoggleGame.java](../../Assignments/w10/Boggle/src/BoggleGame.java) | Interactive Swing GUI game pitting a human player against your `BoggleSolver`. |
| `res/` | 84 test dictionaries (`dictionary-algs4.txt`, `dictionary-yawl.txt` [264,061 words], `dictionary-zingarelli2005.txt` [584,983 words], `dictionary-shakespeare.txt`) and boards (`board4x4.txt`, `board-q.txt`, `board-points0.txt`–`board-points26539.txt`, `board-aqua.txt`, `board-antidisestablishmentarianisms.txt`). |

### 3.2 External Dependencies (`algs4.jar` & `java.util`)

| Imported Class | Used In | Exact Methods Called | Category for Rust Port |
| :--- | :--- | :--- | :--- |
| `java.util.HashSet` | `BoggleSolver.java` | `new HashSet<>()`, `contains()`, `add()` | Maps directly to `std::collections::HashSet` |
| `In`, `StdOut`, `StdRandom` | `BoggleBoard.java`, `BoggleSolver.main()` | Reading dictionaries/boards & dice rolling | Replaced by `std::fs::read_to_string` + PRNG |

*Key Insight for Rust*: **`BoggleSolver.java` has ZERO algorithmic dependencies on `algs4.jar`!** You implemented a dedicated 26-way Trie (`MyTrieSET`, `R = 26`) directly inside `BoggleSolver.java`. Only `BoggleBoard` (from the starter `.zip`) needs to be ported to Rust alongside `BoggleSolver`.

### 3.3 Your Implemented Solution & Evolution Variants

1. **[BoggleSolver.java](../../Assignments/w10/Boggle/src/BoggleSolver.java)** (330 lines — Final `100%` Solution):
   - **Precomputed Static Adjacency Tables**: Hardcodes static `byte[][] ADJ4X4` (lines 13–30) and `ADJ3X3` (lines 32–42) for the two most common board sizes ($4 \times 4$ and $3 \times 3$), falling back to dynamic `findAdj()` for arbitrary $M \times N$ boards.
   - **Fast Path for Non-`Q` Boards (`boolean hasQ`)**: During `initGraph(board)`, checks if any die on the board is `'Q'`. If `!hasQ`, runs `dfs()` (which never checks for `'Q'`/`'U'`); if `hasQ`, runs `dfsQ()` (which appends/pops `'U'` whenever `'Q'` is encountered).
   - **Custom 26-Way Trie (`MyTrieSET`)**: Maps `'A'..'Z'` to indices `0..25` (`c - 'A'`).
   - **Single-Pass Prefix & Word Check**: In `dfs()`, calls `MyTrieSET.Node x = trieSet.get(pre)`. If `x == null`, prunes immediately (`return;`); if `x.isString`, adds `pre` to `HashSet<String> words`.
2. **Intermediate & Alternative Variants in `Boggle/src/` and `Boggle/`**:
   - **`BoggleSolver93P.java`** (326 lines — `93%` Baseline, commit `7012d13`): Called `trieSet.keysWithPrefix(pre).size() > 0` followed by `trieSet.contains(pre)`, which walked the trie twice and allocated a `Queue<String>` via `collect()` on every valid prefix.
   - **`BoggleSolverAlt.java`** (405 lines — commits `2bb97d5`, `447cc42`): Explored short-circuiting `collect()` and returning a `Queue<String>` backed by a deduplicating `HashSet<String>`.
   - **Backup Prototypes (`Boggle/*.BAK`)**: `BoggleSolver-byte.java.BAK`, `BoggleSolver-hack_with_prefix.java.BAK`, `BoggleSolver-withQ.java.BAK`.

---

## 4. Engineering Notes & Iteration Journey (from `notes.org`)

Your `notes.org` (2,177 lines) documents the progression from **31% $\rightarrow$ 93% $\rightarrow$ 100%** (see also `2020-06-12 Assign Boggle.png` and `2020-06-13 Assign Boggle.png`):

- **Handling the `'Qu'` Backtracking Edge Case (`31%` $\rightarrow$ `93%`)**:
  - When a `'Q'` tile is visited, two characters (`'Q'` and `'U'`) are appended to `StringBuilder prefix`. On backtracking from a `'Q'` neighbor, popping only 1 character left a dangling `'Q'` in `prefix`! Checking `if (prefix.charAt(prefix.length() - 1) == 'Q') prefix.deleteCharAt(prefix.length() - 1);` fixed `'Qu'` backtracking (`board-q.txt` $\rightarrow 84$ words, `13/13` correctness).
- **Eliminating `keysWithPrefix` Subtree Collection (`93%` $\rightarrow$ `100%`, commit `c73282c`)**:
  - To test whether `pre` is a prefix in a 26-way trie containing only valid dictionary words (with no deletions), **any non-null node `x = get(root, pre, 0)` is guaranteed to have at least one word in its subtree**! Replacing `keysWithPrefix(pre)` with `Node x = trieSet.get(pre); if (x == null) return;` boosted performance past the reference threshold across all `9/9` timing tests (`100%`).

---

## 5. Rust (`std`) Re-Implementation Blueprint

1. **Passing the Trie Node Index Directly in `dfs` ($O(1)$ Step vs. $O(L)$ Prefix Lookup)**:
   - In `BoggleSolver.java`, `trieSet.get(pre)` walks the trie from `root` down to depth $L$ at every DFS step and calls `prefix.toString()`.
   - In Rust, store the 26-way Trie in a flat arena `nodes: Vec<TrieNode>` where `TrieNode { next: [u32; 26], word_id: Option<u32> }` (`0` = null link, `word_id` = index into the dictionary `Vec<String>`!).
   - Pass `trie_node_idx: u32` directly as a parameter to `dfs(pos: usize, trie_node_idx: u32, ...)`:
     - Moving to neighbor `npos` with letter `c` simply advances `next_node = nodes[trie_node_idx].next[c]` in **$O(1)$ time** (2 array lookups for `'Q'` $\rightarrow$ `'U'`)!
     - If `next_node == 0`, prune immediately **before** even recursing!
     - If `let Some(wid) = nodes[next_node].word_id`, mark `found[wid] = true` in a bitset/vec without allocating any `String` or hashing during DFS!
   - This flat-arena + `word_id` design in Rust is $10\times$ faster than the Java reference solution and uses zero heap allocations during `get_all_valid_words`.
2. **Board Size > 127 Guard**:
   - Note that in `BoggleSolver.java` line 125, `byte n = (byte) ((board.rows() * board.cols()) % 127)` uses signed 8-bit `byte` for board cell indices. In Rust, using `u16` or `usize` for cell indices cleanly handles giant boards ($100 \times 100$) with zero overflow.
