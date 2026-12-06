# Week 5 (Part II): Regular Expressions, Data Compression & Burrows-Wheeler

- **Course**: [Algorithms, Part II](../../README.md) — Princeton University (Coursera)
- **Week**: 5 of 6 (Part II — Overall Week 11)
- **Topics**: Regular Expressions (`Pattern Matching`, `Nondeterministic Finite Automata (NFA)`, `Thompson's Construction`, `Digraph Reachability Simulation`) & Data Compression (`Run-Length Encoding`, `Huffman Prefix-Free Codes`, `LZW Compression`, `Burrows-Wheeler Transform`)
- **Programming Assignment**: [Burrows-Wheeler](../../Assignments/w11/) (`Assign -> ../../Assignments/w11/`)
- **Final Score**: **100 / 100** (Correctness: `70/70`, Memory: `10/10`, Timing: `163/163` — see `2020-06-17 Burrows–Wheeler Assignment.png`)

---

## 1. Course Curriculum & Lectures

- **Weekly Overview Capture**: `00_Overview.png`

### 1.1 Module 01 — Regular Expressions (`01 - Regular Expressions/`)

Solves the general regular expression pattern-matching problem in **$O(M N)$ worst-case time** (avoiding exponential backtracking in regex engines!) by compiling an $M$-character regex into a **Nondeterministic Finite Automaton (NFA)** and simulating it via `DirectedDFS` reachability.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Regular Expressions**: Fundamental operations: **concatenation** (`AB`), **closure** (`A*`), **alternation / or** (`A|B`), and parentheses; shorthand syntax (`.`, `[A-Z]`, `+`, `?`, `{k}`); why Java/Perl/Python backreference regex engines can suffer $O(2^M)$ ReDoS exponential blowup | `01_01.png` |
| `02.mp4` | `02.txt` | **REs and NFAs**: Kleene's Theorem (duality between regular expressions and finite-state automata); black **match transitions** (consume character `re[i]` advancing to `i + 1`) vs. red **$\epsilon$-transitions** (change state without consuming text) | `02_01a.png`, `02_01b.png` |
| `03.mp4` | `03.txt` | **NFA Simulation**: Represent $\epsilon$-transitions as a `Digraph G` on states $0 \dots M$; maintain set of all active states reachable via multi-source `DirectedDFS` ($O(M)$ per text character $\implies O(M N)$ total time for $N$-character text!) | `03_01a.png`, `03_02.png` |
| `04.mp4` | `04.txt` | **NFA Construction (Thompson's Algorithm)**: Build the $\epsilon$-transition `Digraph` in $\Theta(M)$ time and space using a pushdown `Stack<Integer>` of operator indices (`(` and `|`) | `04_01.png` |
| `05.mp4` | `05.txt` | **Regular Expression Applications**: `GREP` (Generalized Regular Expression Parser), lexical analysis (`lex`), compiler design, computational biology, Constitutional legality of NFA source code | `05_01.png`, `2020-06-14 Interview Questions Regular Expressions.png` |

---

### 1.2 Module 02 — Data Compression (`02 - Data Compression/`)

Studies lossless data compression models: static vs. dynamic vs. adaptive models, Run-Length Encoding, Huffman coding, and LZW coding.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Introduction to Data Compression**: Lossless vs. lossy compression; compression ratio $C(B) / |B|$; binary I/O streams (`BinaryStdIn`, `BinaryStdOut`, `BinaryDump`, `HexDump`, `PictureDump`); **Universal Compression Impossibility Proof** (counting argument / Pigeonhole Principle: no algorithm can compress every bitstring!) | `01_01a.png`, `01_01b.png` |
| `02.mp4` | `02.txt` | **Run-Length Encoding (RLE)**: Alternating counts of 0s and 1s (8-bit counts $0 \dots 255$, inserting a 0-length run when a run exceeds 255); fax machines (ITU-T T.4) and bitmap compression | `02_01.png` |
| `03.mp4` | `03.txt` | **Huffman Compression**: Variable-length **prefix-free codes** represented as a binary trie (characters only at leaves); **Shannon-Fano** (not optimal) vs. **Huffman's Greedy Bottom-Up Trie Construction** via `MinPQ<Node>` (repeatedly merging the two lowest-frequency subtries in $O(N + R \log R)$ time); preorder bit-stream serialization of the trie (`0` for internal node, `1` + 8-bit char for leaf) | `03_01a.png`, `03_01b.png`, `03_02.png` |
| `04.mp4` | `04.txt` | **Lempel-Ziv-Welch (LZW) Compression**: Fixed-width codewords ($W = 12$ bits $\implies 4096$ entries) for variable-length substrings; adaptive symbol table built on the fly without transmitting the table: **Compression** uses `TST<Integer>` (`longestPrefixOf`), **Expansion** uses `String[4096]` (handling the tricky `c + s + c` lookahead corner case `val = val + val.charAt(0)`) | `04_01.png`, `2020-06-14 Interview Questions Data Compression.png` |

---

### 1.3 Local Course Resources

- **Lecture Slides**:
  - `54_RegularExpressions.pdf`
  - `55_DataCompression.pdf`
- **Interview Questions**:
  - `2020-06-14 Interview Questions Regular Expressions.png` (Challenging REs, Exponential-size DFA, Extensions to NFA: multiway or, `+`, `{k}`)
  - `2020-06-14 Interview Questions Data Compression.png` (Ternary Huffman codes, Uniquely decodable codes, Move-to-front coding in $O(N \log R)$ using Red-Black BST)

---

## 2. Programming Assignment: Burrows-Wheeler Data Compression

- **Assignment Directory**: [../../Assignments/w11/](../../Assignments/w11/) (symlinked via `Assignment`)
- **Official Spec & FAQ**: [README.md](../../Assignments/w11/README.md) | [FAQ_Burrows-Wheeler.md](../../Assignments/w11/FAQ_Burrows-Wheeler.md)
- **Starter Archive**: `burrows.zip`

### 2.1 Problem Statement & Pipeline Architecture

Implement the **Burrows-Wheeler data compression algorithm** (the core algorithm behind `bzip2`), which chains three stages in a Unix pipe:

$$\text{Input} \xrightarrow{\text{BurrowsWheeler (-)}} \text{BWT}(s) \xrightarrow{\text{MoveToFront (-)}} \text{MTF} \xrightarrow{\text{Huffman (-)}} \text{Compressed Bitstream}$$
$$\text{Compressed} \xrightarrow{\text{Huffman (+)}} \text{MTF} \xrightarrow{\text{MoveToFront (+)}} \text{BWT}(s) \xrightarrow{\text{BurrowsWheeler (+)}} \text{Original Input}$$

1. **`CircularSuffixArray`** (Fundamental data structure for BWT):
   - Given a string $s$ of length $n$, considers all $n$ circular suffixes (cyclic rotations) sorted lexicographically without explicitly allocating $n$ new `String` objects ($O(n)$ space).
   - `index(int i)` returns the original starting offset of the $i$-th sorted suffix.
2. **`BurrowsWheeler`**:
   - **`transform()` (`-`)**: Reads string $s$ from `BinaryStdIn`, outputs the 32-bit integer `first` (the row index where the original string $s$ appears in the sorted circular suffixes, i.e., `csa.index(first) == 0`), followed by the $n$ characters of the **last column `t[]`** of the sorted suffixes (`t[i] = s.charAt((csa.index(i) + n - 1) % n)`). Grouping identical contexts together causes equal characters to cluster into long runs in `t[]`!
   - **`inverseTransform()` (`+`)**: Reads `first` and `t[]`, and reconstructs the original string $s$ in **$\Theta(n + R)$ linear time**:
     - The first column of the sorted suffixes is simply `t[]` sorted (`sortedT[]`).
     - Key-indexed counting (`R = 256`) simultaneously sorts `t[]` into `sortedT[]` AND populates `next[jx] = ix` in a single pass!
     - Starting at `ix = first`, outputs `sortedT[ix]` and advances `ix = next[ix]` $n$ times.
3. **`MoveToFront`**:
   - **`encode()` (`-`)**: Maintains an ordered sequence of the $R = 256$ extended ASCII characters. For each input byte `c`, outputs its current 8-bit position `ix` in the sequence and moves `c` to the front (index `0`). Converts the clustered character runs from BWT into small integers (`0`, `1`, `2`) that Huffman compresses tightly!
   - **`decode()` (`+`)**: Reads each 8-bit index `ix`, outputs the character at position `ix`, and moves that character to the front.

---

## 3. Codebase & Dependency Mapping (Starter vs. `algs4.jar` vs. Your Implementation)

### 3.1 Provided in Starter `burrows.zip`

- **Zero starter Java classes** — `MoveToFront.java`, `CircularSuffixArray.java`, and `BurrowsWheeler.java` were written from scratch.
- **Test Datasets (`res/`)**: 60 text and binary files (`abra.txt`, `abra.txt.bwt`, `abra.txt.mtf`, `abra.txt.bwt.mtf.huf`, `aesop.txt`, `amendments.txt`, `dickens.txt`, `mobydick.txt`, `pi.txt`, `rand10K.bin`, `us.gif`, `CS_bricks.jpg`).

### 3.2 External Dependencies (`algs4.jar` & `java.util`)

| Imported Class | Used In | Exact Methods Called | Category for Rust Port |
| :--- | :--- | :--- | :--- |
| `BinaryStdIn` | `MoveToFront.java`, `BurrowsWheeler.java` | `isEmpty()`, `readChar()`, `readInt()`, `readString()` | **Must implement in Rust** (`algs4_rs::bitstream::BinaryIn` or `std::io::Read` for byte-aligned BWT/MTF!) |
| `BinaryStdOut` | `MoveToFront.java`, `BurrowsWheeler.java` | `write(byte)`, `write(char)`, `write(int)`, `write(String)`, `flush()`, `close()` | **Must implement in Rust** (`algs4_rs::bitstream::BinaryOut` or `std::io::Write`) |
| `Huffman`, `HexDump` | CLI pipeline verification | `java edu.princeton.cs.algs4.Huffman -/+` | **Implement `algs4_rs::huffman` in Rust** to run the full 3-stage `bzip2`-style pipeline natively in Rust! |
| `java.util.LinkedList` | `MoveToFront.java` | `indexOf()`, `get()`, `remove()`, `add(0, ch)` | Replaced by a stack-allocated `[u8; 256]` array in Rust! |

### 3.3 Your Implemented Solution

1. **[CircularSuffixArray.java](../../Assignments/w11/Burrows-Wheeler/src/CircularSuffixArray.java)** (150 lines):
   - Stores only `private final String str`, `private final int n`, and `private final int[] circSuffixes` (`0 .. n-1`).
   - **Inner `Quick3StrSort` Class**: Implements **3-Way String Quicksort** (`sort(lo, hi, d)`) directly over the integer offset array `circSuffixes[]`, where `charAt(int ix, int d)` returns `-1` when `d == n` (preventing infinite recursion on all-equal characters like `"AAAAAAAAAA"`) and `str.charAt((ix + d) % n)` otherwise, with Insertion Sort cutoff `CUTOFF = 15`.
2. **[BurrowsWheeler.java](../../Assignments/w11/Burrows-Wheeler/src/BurrowsWheeler.java)** (114 lines):
   - `transform()`: Uses `CircularSuffixArray` to compute `first` and `t[]` in $O(n \log n)$ average time and $O(n)$ space.
   - `inverseTransform()`: Uses `buildTNext` / `sort(char[] t, char[] sortedT)` (Key-Indexed Counting with `R = 256` and `int[] count = new int[R + 1]`) to compute both `sortedT[]` and `int[] next` in a single $\Theta(n + R)$ pass (`int jx = count[t[ix]]++; sortedT[jx] = t[ix]; next[jx] = ix;`), reconstructing the string in $\Theta(n)$ time.
3. **[MoveToFront.java](../../Assignments/w11/Burrows-Wheeler/src/MoveToFront.java)** (60 lines):
   - Initializes a `LinkedList<Character>` of size $R = 256$ (`0..255`), performing `indexOf(ch)` / `get(ix)`, `remove(ix)`, and `add(0, ch)` on each byte.
4. **Backup Prototype**:
   - `CircularSuffixArray.java.BAK`: Earlier version before tuning `Quick3StrSort` cutoff and depth termination.

---

## 4. Engineering Notes & Iteration Journey (from `notes.org`)

Your `notes.org` (4,976 lines) and git commits (`c30bd24` $\rightarrow$ `d0cdaaa`) document the progression from **86% $\rightarrow$ 99% $\rightarrow$ 100%**:

- **Linear-Time `next[]` Construction via Key-Indexed Counting (`86%` $\rightarrow$ `99%`)**:
  - Initially, building `next[]` without exploiting the **stability** of Key-Indexed Counting failed timing and binary file tests. Realizing that in Key-Indexed Counting, the $k$-th occurrence of character `c` in `t[]` (at index `ix`) is placed at index `jx = count[t[ix]]++` in `sortedT[]` means `next[jx] = ix` is computed **for free inside the distribution loop** in $\Theta(n + R)$ time!
- **Cutting String Allocations in `BurrowsWheeler` & `CircularSuffixArray` (`99%` $\rightarrow$ `100%`, commit `d0cdaaa`)**:
  - Buffering output characters into `char[] chary = new char[n]` and writing `BinaryStdOut.write(new String(chary))` once (instead of calling `BinaryStdOut.write(char)` inside the loop or building `StringBuilder`) passed all **163/163 timing tests and 70/70 correctness tests (`100%`)**.

---

## 5. Rust (`std`) Re-Implementation Blueprint

1. **Byte-Slice (`&[u8]`) Representation Instead of UTF-16 `String`**:
   - In Java, `BinaryStdIn.readString()` packs arbitrary binary bytes (like `us.gif` or `rand10K.bin`) into lower 8 bits of 16-bit `char`s inside a `String`.
   - In Rust, `String` requires valid UTF-8, whereas BWT and Move-to-Front operate on **arbitrary 8-bit byte streams (`&[u8]` / `Vec<u8>`)**! Designing `CircularSuffixArray::new(input: &[u8])`, `BurrowsWheeler`, and `MoveToFront` over `&[u8]` / `impl Read` / `impl Write` is cleaner, handles binary files (`us.gif`, `rand10K.bin`) natively, and uses half the memory of Java's UTF-16 `char`.
2. **Stack-Allocated `[u8; 256]` for `MoveToFront`**:
   - Replace Java's heap-allocated `LinkedList<Character>` (which allocates a 24-byte node on every single byte read!) with a stack-allocated `[u8; 256]` array in Rust, using `memchr` / slice position + `copy_within(0..ix, 1)` to shift the prefix in a single L1-cache-resident SIMD register move!
3. **Golden File Verification**:
   - `Algo_Assign/w11/Burrows-Wheeler/res/` includes `abra.txt`, `abra.txt.bwt`, `abra.txt.mtf`, and `abra.txt.bwt.mtf.huf`—allowing your Rust unit tests to verify each stage (`BWT`, `MTF`, `Huffman`) byte-for-byte against Princeton's golden binary files!
