# Week 4: Priority Queues, Elementary Symbol Tables & 8-Puzzle

- **Course**: [Algorithms, Part I](../../README.md) — Princeton University (Coursera)
- **Week**: 4 of 6 (Part I)
- **Topics**: Binary Heaps (`Priority Queues`, `Heapsort`, `Event-Driven Simulation`) & Symbol Tables / Binary Search Trees (`Unordered/Ordered ST`, `Binary Search`, `BST Operations`, `Hibbard Deletion`)
- **Programming Assignment**: [8-Puzzle (Slider Puzzle)](../../Assignments/w04/) (`Assign -> ../../Algo_Assign/w4`)
- **Final Score**: **100 / 100** (Correctness: `51/51`, Memory: `11/11`, Timing: `125/125`)

---

## 1. Course Curriculum & Lectures

### 1.1 Module 01 — Priority Queues (`01 - Priority Queues/`)

Generalizes stacks and queues to support removing the **largest** (or **smallest**) key efficiently via complete binary heap-ordered trees.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **API & Elementary Implementations**: `MaxPQ` / `MinPQ`, unordered array ($O(1)$ insert, $O(N)$ delMax) vs. ordered array ($O(N)$ insert, $O(1)$ delMax); top-$M$ stream filtering in $O(N \lg M)$ time and $O(M)$ space | `01_01.png` |
| `02.mp4` | `02.txt` | **Binary Heaps**: Complete binary tree stored in 1-indexed array `pq[1..N]` (parent at `k/2`, children at `2k` and `2k+1`); **Peter Principle** bottom-up reheapify (`swim`) in $\le 1 + \lg N$ compares and top-down reheapify (`sink`) in $\le 2 \lg N$ compares; key immutability | `02_01.png`, `02_02.png` |
| `03.mp4` | `03.txt` | **Heapsort**: Phase 1 bottom-up heap construction (`for (k = N/2; k >= 1; k--) sink(k)`) in **linear** $\le 2N$ compares; Phase 2 sortdown (`exch(1, N--)`, `sink(1)`) in $\le 2 N \lg N$ compares. First **in-place** $O(N \lg N)$ worst-case sort (unstable, poor cache locality) | `03_01.png` |
| `04.mp4` | `04.txt` | **Event-Driven Simulation**: Hard-disc particle collision simulation (`CollisionSystem`) using a `MinPQ` of future time-ordered collision events instead of discrete time-stepping | `04_01.png`, `Interview Questions Priority Queues Coursera-p1.png` |

---

### 1.2 Module 02 — Elementary Symbol Tables (`02 - Elementary Symbol Tables/`)

Introduces associative key-value lookup tables (`ST<Key, Value>`), ordered symbol table operations, and Binary Search Trees (BSTs).

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Symbol Table API**: `put`, `get`, `delete`, `contains`, `keys`; conventions (no `null` keys/values, `get` returns `null` if absent, `put` overwrites); `equals()` contract & key immutability | `01_01.png` |
| `02.mp4` | `02.txt` | **Elementary Implementations**: Sequential search in unordered linked list ($O(N)$ search/insert) vs. Binary search in ordered parallel arrays `keys[]`/`vals[]` ($O(\lg N)$ search, $O(N)$ insert due to array shifting) | `02_01.png` |
| `03.mp4` | `03.txt` | **Ordered Operations**: `min`, `max`, `floor`, `ceiling`, `rank` (number of keys $< k$), `select` ($k$-th smallest key), range count/search `size(lo, hi)` | `03_01.png` |
| `04.mp4` | `04.txt` | **Binary Search Trees (BSTs)**: Symmetric order invariant (left subtree keys $<$ node key $<$ right subtree keys); recursive `get` and `put`; correspondence with Quicksort partitioning ($\approx 1.39 \lg N$ average depth for random insertions, $O(N)$ worst-case degenerate tree) | `04_01.png` |
| `05.mp4` | `05.txt` | **Ordered Operations in BSTs**: Computing `floor`, `ceiling`, subtree `count` field for $O(h)$ `rank`/`select`, and in-order traversal (`keys()`) | `05_01a.png`, `05_01b.png` |
| `06.mp4` | `06.txt` | **Deletion in BSTs**: Lazy tombstone deletion vs. **Hibbard Deletion** (replacing a 2-child node with its in-order successor `min(t.right)`); why repeated asymmetric Hibbard deletions degrade average tree height to $\Theta(\sqrt{N})$ | `06_01a.png`, `Interview Questions Elementary Symbol Tables Coursera-p1.png` |

---

### 1.3 Local Course Resources

- **Lecture Slides**:
  - `01_PriorityQueues.pdf`
  - `02_ElementarySymbolTables.pdf`
  - `03_BinarySearchTrees.pdf`
- **Precept & Exam Review Notes (`../Resources/`)**:
  - `cm8-8puzzle.pdf` (also in `../Resources/cm08-8puzzle.pdf`) — Detailed precept walkthrough of the A* algorithm and 8-Puzzle optimizations
  - `cm09-testReview.pdf` — Midterm review covering Union-Find, Sorts, Priority Queues, and BSTs
- **Interview Questions**:
  - `Interview Questions Priority Queues Coursera-p1.png` & `Interview Questions Priority Queues Coursera-p2.png` (Dynamic median using MaxPQ + MinPQ, Randomized priority queue, Taxicab numbers $a^3 + b^3 = c^3 + d^3$)
  - `Interview Questions Elementary Symbol Tables Coursera-p1.png` & `Interview Questions Elementary Symbol Tables Coursera-p2.png` (Java autoboxing `equals`, Check if a binary tree is a BST, Inorder traversal with constant extra space / Morris traversal, Web tracking)

---

## 2. Programming Assignment: 8-Puzzle (Slider Puzzle)

- **Assignment Directory**: [../../Assignments/w04/](../../Assignments/w04/) (symlinked via `Assignment`)
- **Official Spec & FAQ**: [README.md](../../Assignments/w04/README.md) | [FAQ_Slider_Puzzle.md](../../Assignments/w04/FAQ_Slider_Puzzle.md)
- **Starter Archive**: `init_8puzzle.zip`

### 2.1 Problem Statement & Required APIs

Solve the $n \times n$ sliding tile puzzle ($2 \le n < 128$, with tiles $1 \dots n^2 - 1$ and blank `0`) in the **minimum number of moves** using the **A\* search algorithm** backed by a `MinPQ`:

1. **`Board`** (Immutable $n \times n$ grid):
   - `dimension()`: board size $n$.
   - `hamming()`: number of tiles in the wrong position (excluding blank `0`).
   - `manhattan()`: sum of vertical + horizontal distances ($\Delta r + \Delta c$) of all non-blank tiles from their goal positions.
   - `isGoal()`: whether all tiles are in goal position ($1 \dots n^2 - 1$, trailing `0`).
   - `equals(Object y)`: structural deep equality.
   - `neighbors()`: all $2, 3,$ or $4$ boards reachable by sliding an adjacent tile into the blank square.
   - `twin()`: a board obtained by exchanging **any single pair of non-blank tiles** (used to detect unsolvable boards, since exactly one of a board and its twin is solvable!).
2. **`Solver`**:
   - Runs A\* search using **Manhattan priority** $f(x) = g(x) + h(x) = \text{moves}(x) + \text{manhattan}(x)$ simultaneously (in lockstep) on `initial` and `initial.twin()`.
   - Critical optimizations required for `100%`:
     1. **Grandparent Pruning**: Never enqueue a neighbor if its board equals the previous search node's board (`cnode.prev.board`).
     2. **Manhattan Distance Caching**: Compute `manhattan()` once per `Board`/`SearchNode` instead of recomputing during every `MinPQ` comparison.
     3. **Compact Tile Memory (`char[][]` or `short[]`)**: Use 16-bit `char`/`short` instead of 32-bit `int` to pass the strict memory limit on `Board`.

---

## 3. Codebase & Dependency Mapping (Starter vs. `algs4.jar` vs. Your Implementation)

### 3.1 Provided in Starter `init_8puzzle.zip`

| File / Directory | Purpose |
| :--- | :--- |
| [PuzzleChecker.java](../../Assignments/w04/SliderPuzzle/src/PuzzleChecker.java) | Batch test runner that iterates over command-line `res/puzzle*.txt` files and prints `filename: min_moves`. |
| `res/puzzle*.txt` | **175 test puzzle files** ranging from `puzzle00.txt`–`puzzle50.txt`, `puzzle2x2-unsolvable1.txt`, `puzzle3x3-unsolvable1.txt`, `puzzle4x4-unsolvable.txt`, up to `puzzle4x4-80.txt`! |

### 3.2 External Dependencies (`algs4.jar`)

| Imported Class | Used In | Exact Methods Called | Category for Rust Port |
| :--- | :--- | :--- | :--- |
| `MinPQ<SearchNode>` | `Solver.java` | `new MinPQ<>()`, `insert(node)`, `delMin()` | Replaced by `std::collections::BinaryHeap<Reverse<SearchNode>>` |
| `Queue<Board>` | `Board.java` | `new Queue<>()`, `enqueue(board)` (for `neighbors()`) | Replaced by `std::vec::Vec<Board>` (or `VecDeque<Board>`) |
| `Stack<Board>` | `Solver.java` | `new Stack<>()`, `push(board)` (to reverse parent pointer chain in `solution()`) | Replaced by `Vec<Board>` + `.reverse()` |
| `In`, `StdOut` | `Solver.java`, `PuzzleChecker.java` | File reading & printing | Replaced by `std::fs::read_to_string` |

*Key Insight for Rust*: **All three `algs4.jar` data structures used in Week 4 (`MinPQ`, `Queue`, `Stack`) map 1-to-1 to Rust's `std::collections` (`BinaryHeap`, `VecDeque`, `Vec`)!**

### 3.3 Your Implemented Solution

1. **[Board.java](../../Assignments/w04/SliderPuzzle/src/Board.java)** (412 lines):
   - **Memory-Compact Representation**: Stores tiles as `private final char[][] tiles` (16-bit unsigned values in Java, supporting up to $n = 128$ since $n^2 = 16,384 < 65,535$). Provides a `public Board(int[][] tiles)` constructor for API compliance and a `private Board(char[][] tiles)` constructor for internal neighbor/twin creation without `int[][]` conversion overhead!
   - **Eager Invariant Caching**: Computes and caches `hdist = hammingDist()`, `mdist = manhattanDist()`, and `goal = goal()` as `final` fields in the constructor, making `hamming()`, `manhattan()`, and `isGoal()` pure **$O(1)$ field reads**.
   - **Deterministic `twin()`**: Exchanges the first tile (`px1 = 1`) and last tile (`px2 = n * n`), advancing `px1++` or decrementing `px2--` if either is the blank tile `0`.
   - **Extensive Unit Tests**: Built-in `main()` running `testEquals()`, `testHamming()`, `testManhattan()`, `testGoal()`, `testNeighbors()`, and `testMyTwin()`.
2. **[Solver.java](../../Assignments/w04/SliderPuzzle/src/Solver.java)** (129 lines):
   - **`SearchNode`**: Stores `Board board`, `int numMoves`, `SearchNode prev`, and cached `int dist = board.manhattan()`. Implements `Comparable<SearchNode>` comparing `(this.dist + this.numMoves) - (that.dist + that.numMoves)`.
   - **Alternating Dual-PQ A\* Loop**:
     - Initializes `pqi` with `initial` and `pqt` with `initial.twin()`.
     - Alternates `pq = (pq == pqi) ? pqt : pqi` and `ind = (ind == '0') ? '1' : '0'` on every step.
     - Applies grandparent pruning (`if (cnode.prev != null && nb.equals(cnode.prev.board)) continue;`).
     - Reconstructs the shortest path in `solution()` by walking `cnode = cnode.prev` and pushing onto a `Stack<Board>`.

---

## 4. Engineering Notes & Iteration Journey (from `notes.org`)

Your `notes.org` (9,174 lines) and git commits (`d8d352a` $\rightarrow$ `64972b3`) capture the evolution from **42% $\rightarrow$ 63% $\rightarrow$ 98% $\rightarrow$ 100%**:

- **Immutability of `twin()` (`42%` $\rightarrow$ `63%`, commit `1fc850a`)**:
  - Initially, `swapTile()` mutated `this.tiles` in place before constructing the twin `Board`, corrupting the original board! Cloning `char[][] ntiles = cpyBoard(this.tiles)` before swapping fixed `Board` immutability.
- **Lockstep Twin A\* & Grandparent Pruning (`64%` $\rightarrow$ `98%` $\rightarrow$ `100%`, commits `37c4d6c`, `8503040`)**:
  - Completing the alternating `pqi` / `pqt` loop and caching Manhattan distance unlocked **125/125 timing tests**.
- **Switching from `int[][]` to `char[][]` (`100%` + Memory Optimization, commit `64972b3`)**:
  - Replaced `int[][]` with `char[][]` and added the private `Board(char[][] tiles)` constructor so `neighbors()` and `twin()` never allocate temporary `int[][]` arrays, cutting board memory in half.
- **Mathematical Solvability Bonus Exploration (`<2020-03-06 Fri>`)**:
  - In `notes.org`, you also explored the mathematical **inversion-count solvability criterion** (for odd $n$, a board is solvable iff the number of inversions is even; for even $n$, iff $(\text{inversions} + \text{blank\_row})$ has the same parity as the goal board), which determines solvability in $O(n^2 \log n)$ or $O(n^4)$ time **without running a second twin A\* priority queue**!

---

## 5. Rust (`std`) Re-Implementation Blueprint

1. **Flat 1D `Vec<u16>` (or `Box<[u16]>`) Board Representation**:
   - In Rust, avoid `Vec<Vec<u16>>` (nested heap allocations). Store `tiles: Box<[u16]>` of length $n^2$, plus `blank_pos: usize`, `manhattan: u32`, `hamming: u32`, and `n: u8`.
   - Storing `blank_pos` directly in `Board` eliminates the $O(n^2)$ `locateBlank()` scan during `neighbors()`, making neighbor generation and incremental Manhattan updates ($\Delta \text{manhattan} \in \{-1, +1\}$ for the single moved tile!) **$O(1)$ beyond cloning the $n^2$ slice**!
2. **Parent Pointer Chain Without GC**:
   - In Java, multiple child `SearchNode`s share a reference to their parent `cnode.prev` via GC.
   - In Rust, instead of `Rc<SearchNode>` (heap allocation per node), store explored nodes in a flat arena `nodes: Vec<SearchNode>` where `prev: Option<usize>` is an integer index into `nodes`, and push small `(priority, node_idx)` tuples into `std::collections::BinaryHeap<Reverse<(u32, u32, usize)>>`! This is both 100% safe Rust and dramatically faster and more cache-friendly than `Rc`.
3. **Automated Cargo Tests**:
   - Port `PuzzleChecker.java` to run against the `res/puzzle*.txt` suite (whose filenames encode the exact expected move count, e.g. `puzzle27.txt` $\implies 27$ moves, `puzzle*-unsolvable*.txt` $\implies$ `None`!).
