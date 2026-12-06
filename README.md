# Princeton University — Algorithms, Part I & Part II

- **Platform**: Coursera — Princeton University ([Algorithms, Part I](https://www.coursera.org/learn/algorithms-part1) & [Algorithms, Part II](https://www.coursera.org/learn/algorithms-part2))
- **Instructors**: Robert Sedgewick & Kevin Wayne (*Algorithms, 4th Edition*)
- **Completion Timeline**: February – March 2020 (*Part I* — [Completion Part1](Algo_Part1/Congratulations_2020-03-10%20Algorithms,%20Part%20I.png)),  May – June 2020 (*Part II* — [Completion Part2](Algo_Part2/Congratulations_2020-06-20%20Algorithms,%20Part%20II.png))
- **Programming Assignments Hub**: **[`Assignments/README.md`](Assignments/README.md)** — consolidated specifications, FAQs, Java solution inventory (10/10 at 100%), completion tracker, and algorithmic topic index.
- **Next Engineering Goal**: Clean-room re-implementation of all 10 assignments and their required `algs4.jar` primitives in **idiomatic Rust (`std` only)**.

> *Note: Course media, lecture slides, quizzes, starter archives, and personal `.org` notes are kept locally via `.gitignore` and referenced below as plain filenames (`` `...` ``) rather than links.*

---

## 1. Repository Architecture

```text
Princeton_Algos/
├── README.md                        # Master Course Index & Rust Re-Implementation Blueprint (this file)
├── Algo_Part1/                      # Part I: Data Structures, Sorting & Searching (Weeks 1–6)
│   ├── Resources/                   # Companion COS 226 precept decks (cm02..cm22), Java OOP & testing guides
│   ├── Progress-*.png               # Part I progress milestones (Feb–Mar 2020)
│   └── w01/ .. w06/                 # Weekly lectures (videos, subtitles, slides, quizzes) + README.md + Assignment symlink
├── Algo_Part2/                      # Part II: Graphs, Strings, Flows & Intractability (Weeks 7–12)
│   ├── Congratulations_*.png        # Course completion certificate & progress captures (May–Jun 2020)
│   └── w07/ .. w12/                 # Weekly lectures (videos, subtitles, slides, quizzes) + README.md + Assignment symlink
├── Assignments/                     # All programming assignments (w01–w12)
│   ├── README.md                    # Master Assignments Index, Summaries, Java Solutions & Topic Index
│   └── w01/ .. w12/                 # Spec (README.md), FAQ_*.md, starter .zip, Java solutions, notes.org
└── Samples/                         # Introductory Java sample programs
```

---

## 2. Course Curriculum Mapping

> For full assignment summaries, Java source files, FAQ links, completion status, and topic lookup, see **[`Assignments/README.md`](Assignments/README.md)**.

### 2.1 Part I: Fundamental Data Structures, Sorting, and Searching (`Algo_Part1/`)

| Week | Weekly Guide | Lecture Modules & Slide Decks | Companion Precept Resources | Programming Assignment |
| :---: | :--- | :--- | :--- | :--- |
| **w01** | **[Part I — Week 1](Algo_Part1/w01/README.md)** | • **01 - Union-Find** (`w1_15UnionFind.pdf`)<br>• **02 - Analysis of Algorithms** (`w1_14Analysis_of_Algorithms.pdf`) | `cm02-percolation-prep.pdf`<br>`Testing_and_Debugging.pdf`<br>`ExceptionHandling.pdf` | **[Percolation](Assignments/w01/README.md)** |
| **w02** | **[Part I — Week 2](Algo_Part1/w02/README.md)** | • **01 - Stacks and Queues** (`w2_Stacks_and_Queues.pdf`)<br>• **02 - Elementary Sorts** (`w2_Elementary_Sorts.pdf`) | `cm04-amortization-queues-post.pdf`<br>`Inheritance.pdf` | **[Queues](Assignments/w02/README.md)** |
| **w03** | **[Part I — Week 3](Algo_Part1/w03/README.md)** | • **01 - Mergesort** (`w3_Mergesort.pdf`)<br>• **02 - Quicksort** (`w3_Quicksort.pdf`) | `cm06-sorting-interview-post.pdf`<br>`cm07-interview-contd.pdf` | **[Collinear Points](Assignments/w03/README.md)** |
| **w04** | **[Part I — Week 4](Algo_Part1/w04/README.md)** | • **01 - Priority Queues** (`01_PriorityQueues.pdf`)<br>• **02 - Elementary Symbol Tables & BSTs** (`02_ElementarySymbolTables.pdf` \| `03_BinarySearchTrees.pdf`) | `cm08-8puzzle.pdf`<br>`cm09-testReview.pdf` | **[Slider Puzzle (8-Puzzle)](Assignments/w04/README.md)** |
| **w05** | **[Part I — Week 5](Algo_Part1/w05/README.md)** | • **01 - Balanced Search Trees** (`01_BalancedSearchTrees.pdf`)<br>• **02 - Geometric Applications of BSTs** (`02_GeometricSearch.pdf`) | — | **[Kd-Trees](Assignments/w05/README.md)** |
| **w06** | **[Part I — Week 6](Algo_Part1/w06/README.md)** | • **01 - Hash Tables** (`01_Hash_Tables.pdf`)<br>• **02 - Symbol Table Applications** (`02_Searching_Applications.pdf`) | `cm14-TestHash.pdf` | *[Transition Week](Assignments/w06/README.md) (no assignment)* |

---

### 2.2 Part II: Graph Algorithms, String Processing, Network Flow, and Intractability (`Algo_Part2/`)

| Week | Weekly Guide | Lecture Modules & Slide Decks | Companion Precept Resources | Programming Assignment |
| :---: | :--- | :--- | :--- | :--- |
| **w07** | **[Part II — Week 1](Algo_Part2/w07/README.md)** | • **01 - Intro** (`00_Intro.pdf`)<br>• **02 - Undirected Graphs** (`41_Undirected_Graphs.pdf`)<br>• **03 - Directed Graphs** (`42_Directed_Graphs.pdf`) | — | **[WordNet](Assignments/w07/README.md)** |
| **w08** | **[Part II — Week 2](Algo_Part2/w08/README.md)** | • **01 - Minimum Spanning Trees** (`43_Minimum_Spanning_Trees.pdf`)<br>• **02 - Shortest Paths** (`44_Shortest_Paths.pdf`) | `cm16-GreedyGraphs.pdf`<br>`cm18-DynamicProgramming.pdf` | **[Seam Carving](Assignments/w08/README.md)** |
| **w09** | **[Part II — Week 3](Algo_Part2/w09/README.md)** | • **01 - Max Flow and Min Cut** (`64_MaxFlow.pdf`)<br>• **02 - Radix Sorts** (`51_StringSorts.pdf`) | — | **[Baseball Elimination](Assignments/w09/README.md)** |
| **w10** | **[Part II — Week 4](Algo_Part2/w10/README.md)** | • **01 - Tries** (`52_Tries.pdf`)<br>• **02 - Substring Search** (`53_Substring_Search.pdf`) | — | **[Boggle](Assignments/w10/README.md)** |
| **w11** | **[Part II — Week 5](Algo_Part2/w11/README.md)** | • **01 - Regular Expressions** (`54_RegularExpressions.pdf`)<br>• **02 - Data Compression** (`55_DataCompression.pdf`) | — | **[Burrows–Wheeler](Assignments/w11/README.md)** |
| **w12** | **[Part II — Week 6](Algo_Part2/w12/README.md)** | • **01 - Reductions** (`65_Reductions.pdf`)<br>• **02 - Linear Programming** (`99_LinearProgramming.pdf`)<br>• **03 - Intractability** (`66_Intractability.pdf`) | `cm20-LinearProgramming.pdf`<br>`cm22-testReview2.pdf` | *[Finale Week](Assignments/w12/README.md) (`overview.org`)* |

---

## 3. Master Rust (`std`) Re-Implementation Blueprint

Because the Princeton assignments were written in Java against `algs4.jar` (`edu.princeton.cs.algs4.*`) and starter `.zip` classes, porting the entire suite to **pure Rust (`std` only, zero external crates)** requires a clear boundary between:
1. **A shared foundation crate (`algs4_rs`)** providing the `algs4.jar` data structures, graph/flow engines, and utilities not present in Rust's `std`.
2. **Domain starter types** supplied in the weekly `.zip` archives.
3. **Standard containers** where `algs4.jar` classes map directly to `std::collections`.

### 3.1 Shared `algs4_rs` Modules to Implement in Rust

| Module in `algs4_rs` | Replaces `edu.princeton.cs.algs4.*` | Required By | Rust (`std`) Design Specification |
| :--- | :--- | :--- | :--- |
| **`algs4_rs::uf`** | `WeightedQuickUnionUF` | **w01** (`Percolation`) | `parent: Vec<usize>`, `size: Vec<usize>`, `count: usize`. Support `new(n)`, `find(&mut self, p) -> usize` (with path halving), `connected(&mut self, p, q) -> bool`, and `union(&mut self, p, q)`. |
| **`algs4_rs::random_stats`** | `StdRandom`, `StdStats` | **w01** (`PercolationStats`), **w02** (`RandomizedQueue`), **w10** (`BoggleBoard`) | Rust's `std` has no public PRNG struct. Implement a 25-line **Xorshift64\*** or **PCG32** PRNG seeded from `SystemTime::now()` (or deterministic seed for tests) supporting `uniform_usize(n)`, `uniform_range(a, b)`, and `shuffle(&mut [T])` (Fisher-Yates), plus `mean(&[f64])` and `stddev(&[f64])`. |
| **`algs4_rs::geom2d`** | `Point2D`, `RectHV` | **w05** (`PointSET`, `KdTree`) | `#[derive(Copy, Clone, Debug, PartialEq)]` structs `Point2D { pub x: f64, pub y: f64 }` (implementing `Eq` and `Ord` via `f64::total_cmp` on `y` then `x`) and `RectHV { pub xmin: f64, pub ymin: f64, pub xmax: f64, pub ymax: f64 }` with `contains`, `intersects`, and `distance_squared_to`. |
| **`algs4_rs::digraph`** | `Digraph`, `DirectedCycle`, `BreadthFirstDirectedPaths` | **w07** (`WordNet`, `SAP`) | • `Digraph`: `adj: Vec<Vec<usize>>`, `indegree: Vec<usize>`, `v()`, `e()`, `add_edge(v, w)`, `adj(v)`, `outdegree(v)`, `reverse()`.<br>• `DirectedCycle`: 3-color (`0=unvisited, 1=on_stack, 2=done`) DFS cycle detector.<br>• `BreadthFirstDirectedPaths`: `dist_to: Vec<u32>`, `edge_to: Vec<u32>` with `from_source(g, s)` and `from_sources(g, iter)` via `VecDeque<usize>`. |
| **`algs4_rs::picture`** | `Picture` | **w08** (`SeamCarver`) | `Picture { width: usize, height: usize, pixels: Vec<u32> }` supporting `get_rgb(col, row) -> u32`, `set_rgb(col, row, rgb)`, plus a parser for the hex RGB matrices embedded in `res/*.printseams.txt` (and optional PPM/PNG loader). |
| **`algs4_rs::flow`** | `FlowEdge`, `FlowNetwork`, `FordFulkerson` | **w09** (`BaseballElimination`) | **Crucial Rust Ownership Pattern**: Store all `FlowEdge { v: usize, w: usize, capacity: f64, flow: f64 }` inside a flat `edges: Vec<FlowEdge>` on `FlowNetwork`, while `adj: Vec<Vec<usize>>` stores **edge indices** into `edges`. `FordFulkerson` runs Edmonds-Karp BFS using `edge_to: Vec<Option<usize>>` and `marked: Vec<bool>` (exposing `value()` and `in_cut(v)`), completely avoiding `Rc<RefCell<FlowEdge>>`! |
| **`algs4_rs::bitstream`** | `BinaryStdIn`, `BinaryStdOut`, `Huffman`, `HexDump` | **w11** (`MoveToFront`, `BurrowsWheeler`) | Bit-buffered `BitReader<R: Read>` (`read_bit`, `read_u8`, `read_u32`, `read_to_end`) and `BitWriter<W: Write>` (`write_bit`, `write_u8`, `write_u32`, `flush`). Include `Huffman` (`compress` / `expand`) so the full 3-stage `BurrowsWheeler \| MoveToFront \| Huffman` pipeline runs natively in Rust! |

---

### 3.2 `algs4.jar` Containers Directly Replaced by Rust `std`

| `algs4.jar` / Java Type | Used In Assignments | Direct Rust `std` Replacement |
| :--- | :--- | :--- |
| `edu.princeton.cs.algs4.Stack<T>` | **w04** (`Solver`), **w08** (`SeamCarver`) | `std::vec::Vec<T>` (`push`, `pop`, `.iter().rev()`) |
| `edu.princeton.cs.algs4.Queue<T>` | **w04** (`Board`), **w05** (`KdTree`), **w10** (`BoggleSolverAlt`) | `std::collections::VecDeque<T>` (or `Vec<T>` when only returning an iterable collection) |
| `edu.princeton.cs.algs4.MinPQ<Key>` | **w04** (`Solver`) | `std::collections::BinaryHeap<std::cmp::Reverse<Key>>` |
| `edu.princeton.cs.algs4.SET<Key>` | **w05** (`PointSET`), **w10** (`BoggleGame`) | `std::collections::BTreeSet<Key>` |
| `java.util.HashMap`, `HashSet` | **w07** (`WordNet`, `SAP`), **w09** (`Baseball`), **w10** (`Boggle`) | `std::collections::{HashMap, HashSet}` |

---

### 3.3 Starter `.zip` Domain Classes to Port to Rust

| Assignment | Starter Class in `.zip` | Porting Requirement |
| :--- | :--- | :--- |
| **w03 (Collinear Points)** | `LineSegment.java`, `Point.java` | Port `Point { x: i32, y: i32 }` and `LineSegment { p: Point, q: Point }`. |
| **w10 (Boggle)** | `BoggleBoard.java` | Port `BoggleBoard` (`from_file`, `new_random_4x4` using `BOGGLE_1992` / `BOGGLE_1983` 16-dice arrays, `rows()`, `cols()`, `get_letter(r, c)`). |

---

### 3.4 Recommended Rust Implementation Order & Key Upgrades

1. **Step 1 — Foundation (`algs4_rs::random_stats` + `algs4_rs::uf`) & Week 1 ([Percolation](Algo_Part1/w01/README.md))**:
   - *Upgrade*: Implement both your dual-UF solution (`ufTb` + `ufT`) and Tarjan's single-UF + 3-bit canonical root status array (`OPEN | TOP | BOTTOM`).
2. **Step 2 — Week 2 ([Queues](Algo_Part1/w02/README.md))**:
   - *Upgrade*: Implement `Deque<T>` using either an index-arena doubly linked list (100% safe Rust) or `NonNull<Node<T>>`, and `RandomizedQueue<T>` using swap-with-last (`swap_remove`).
3. **Step 3 — Week 3 ([Collinear Points](Algo_Part1/w03/README.md))**:
   - *Upgrade*: Exploit Rust's stable `slice::sort_by` with `f64::total_cmp` and the canonical minimal-origin check (`p0 < aux[start]`) to eliminate subsegments in $O(1)$ without auxiliary `Triple` allocations.
4. **Step 4 — Week 4 ([Slider Puzzle / 8-Puzzle](Algo_Part1/w04/README.md))**:
   - *Upgrade*: Store `Board` as a flat 1D `Box<[u16]>` with cached `blank_pos`, and store A\* `SearchNode`s in an index-arena `Vec<SearchNode>` (`prev: Option<usize>`) referenced by `BinaryHeap<Reverse<...>>`.
5. **Step 5 — Foundation (`algs4_rs::geom2d`) & Week 5 ([Kd-Trees](Algo_Part1/w05/README.md))**:
   - *Upgrade*: Arena-allocated `Vec<KdNode>` with `u32` child indices for cache-friendly `range()` and `nearest()` pruning.
6. **Step 6 — Foundation (`algs4_rs::digraph`) & Week 7 ([WordNet](Algo_Part2/w07/README.md))**:
   - *Upgrade*: Add lockstep bidirectional BFS with visited-vertex distance bound pruning inside `SAP`.
7. **Step 7 — Foundation (`algs4_rs::picture`) & Week 8 ([Seam Carving](Algo_Part2/w08/README.md))**:
   - *Upgrade*: Replace recursive DFS `topologicalOrder` in `SeamFinder` with direct row-by-row dynamic programming (`for r in 0..height-1`), since pixel edges only point to `r + 1`.
8. **Step 8 — Foundation (`algs4_rs::flow`) & Week 9 ([Baseball Elimination](Algo_Part2/w09/README.md))**:
   - *Upgrade*: Edge-index `FlowNetwork` + Edmonds-Karp `FordFulkerson` with integer capacities.
9. **Step 9 — Week 10 ([Boggle](Algo_Part2/w10/README.md))**:
   - *Upgrade*: Flat-arena 26-way Trie (`[u32; 26]`) passing `trie_node_idx: u32` directly down the DFS recursion for $O(1)$ per-step prefix transitions and bitset word-ID marking.
10. **Step 10 — Foundation (`algs4_rs::bitstream` + `Huffman`) & Week 11 ([Burrows–Wheeler](Algo_Part2/w11/README.md))**:
    - *Upgrade*: Operate directly on byte slices `&[u8]`, use a stack-allocated `[u8; 256]` array with `copy_within` for `MoveToFront`, and wire `BWT -> MTF -> Huffman` together in memory and CLI pipelines.

---
<p><sub><em>2026, Corto Inc</sub></em></p>
