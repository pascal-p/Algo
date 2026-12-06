# Princeton Algorithms — Programming Assignments (Part I & Part II)

- **Author**: Pascal P
- **Original Java Completion**: Jan–Mar 2020 (Part I), May–Jun 2020 (Part II)
- **Progress**: Java **10 / 10** (100%) | Rust (`std`-only) **0 / 10**
- **Parent Course Index & Rust Blueprint**: [`../README.md`](../README.md)

## Synopsis

This directory consolidates all specifications, FAQs, engineering notes (`notes.org`), starter archives, and completed Java implementations for the Coursera specialization from Princeton University (Robert Sedgewick & Kevin Wayne):
- [Algorithms, Part I](https://www.coursera.org/learn/algorithms-part1/home/welcome) (`w01`–`w06`)
- [Algorithms, Part II](https://www.coursera.org/learn/algorithms-part2/home/welcome) (`w07`–`w12`)

---

## 1. Weekly Assignments & Completion Status

| Course | Week | Assignment (Spec) | FAQ & Notes | Java Status | Rust Re-Impl |
|:---|:---:|:---|:---|:---:|:---:|
| **Part I** | `w01` | [Programming Assignment 1: Percolation](w01/README.md) | [FAQ](w01/FAQ_Percolation.md) \| `notes.org` | Done (100%) | `[ ]` Todo |
| **Part I** | `w02` | [Programming Assignment 2: Queues](w02/README.md) | [FAQ](w02/FAQ_Queues.md) \| `notes.org` | Done (100%) | `[ ]` Todo |
| **Part I** | `w03` | [Programming Assignment 3: Collinear Points](w03/README.md) | [FAQ](w03/FAQ_Collinear_Points.md) \| `notes.org` | Done (100%) | `[ ]` Todo |
| **Part I** | `w04` | [Programming Assignment 4: Slider Puzzle (8-Puzzle)](w04/README.md) | [FAQ](w04/FAQ_Slider_Puzzle.md) \| `notes.org` | Done (100%) | `[ ]` Todo |
| **Part I** | `w05` | [Programming Assignment 5: Kd-Trees](w05/README.md) | [FAQ](w05/FAQ_KD_Trees.md) \| `notes.org` | Done (100%) | `[ ]` Todo |
| **Part I** | `w06` | [Week 6: Transition Week (no assignment)](w06/README.md) | — | — | — |
| **Part II** | `w07` | [Programming Assignment 1: WordNet](w07/README.md) | [FAQ](w07/FAQ_WordNet.md) \| `notes.org` | Done (100%) | `[ ]` Todo |
| **Part II** | `w08` | [Programming Assignment 2: Seam Carving](w08/README.md) | [FAQ](w08/FAQ_SeamCarving.md) \| `notes.org` | Done (100% + Bonus) | `[ ]` Todo |
| **Part II** | `w09` | [Programming Assignment 3: Baseball Elimination](w09/README.md) | [FAQ](w09/FAQ_Baseball_Elimination.md) \| `notes.org` | Done (100%) | `[ ]` Todo |
| **Part II** | `w10` | [Programming Assignment 4: Boggle](w10/README.md) | [FAQ](w10/FAQ_Boggle.md) \| `notes.org` | Done (100%) | `[ ]` Todo |
| **Part II** | `w11` | [Programming Assignment 5: Burrows–Wheeler](w11/README.md) | [FAQ](w11/FAQ_Burrows-Wheeler.md) \| `notes.org` | Done (100%) | `[ ]` Todo |
| **Part II** | `w12` | [Week 12: Finale Week (no assignment)](w12/README.md) | — | — | — |

---

## 2. High-Level Summaries, Topics & Java Implementations

| Week | Assignment | What It Is About | Core Algorithms & Topics | Implemented Java Solutions |
|:---:|:---|:---|:---|:---|
| [`w01`](w01/README.md) | **Percolation** | Model an $n \times n$ grid percolation system and estimate the percolation threshold $p^*$ via Monte Carlo simulation while eliminating virtual-bottom backwash. | Union-Find (`WeightedQuickUnionUF`), Dynamic Connectivity, Monte Carlo Simulation | • [Percolation.java](w01/percolation/Percolation.java) (Dual `WeightedQuickUnionUF` + virtual top/bottom)<br>• [PercolationStats.java](w01/percolation/PercolationStats.java)<br>• `TestPercolation.java` |
| [`w02`](w02/README.md) | **Queues** | Implement a generic double-ended queue (`Deque`) and a uniform-random removal queue (`RandomizedQueue`) with strict worst-case / amortized time and memory bounds. | Doubly Linked Lists, Amortized Resizing Arrays, Generics & Iterators, Knuth/Fisher–Yates Shuffle | • [Deque.java](w02/Queues/src/Deque.java) ($O(1)$ worst-case doubly linked list)<br>• [RandomizedQueue.java](w02/Queues/src/RandomizedQueue.java) ($O(1)$ amortized resizing array + swap-with-last)<br>• [Permutation.java](w02/Queues/src/Permutation.java), `YaQueue.java` |
| [`w03`](w03/README.md) | **Collinear Points** | Recognize all maximal line segments connecting 4 or more collinear points in a 2D plane using both a brute-force check and a fast slope-sorting algorithm. | Mergesort / Quicksort, Custom `Comparable` & `Comparator`, Polar/Slope Sorting, IEEE-754 Edge Cases | • [Point.java](w03/Colinear/src/Point.java) (`compareTo`, `slopeTo`, `slopeOrder`)<br>• [BruteCollinearPoints.java](w03/Colinear/src/BruteCollinearPoints.java) ($\Theta(n^4)$)<br>• [FastCollinearPoints.java](w03/Colinear/src/FastCollinearPoints.java) ($O(n^2 \log n)$ + `Triple` deduplication) |
| [`w04`](w04/README.md) | **Slider Puzzle (8-Puzzle)** | Find the shortest sequence of moves to solve an $n \times n$ sliding tile board and detect unsolvable configurations via parallel twin-board search. | A\* Search, Binary Heap / Priority Queue (`MinPQ`), Admissible Heuristics (Hamming & Manhattan), Game Trees | • [Board.java](w04/SliderPuzzle/src/Board.java) (`char[][]` tiles, cached Hamming/Manhattan, immutable `twin()`)<br>• [Solver.java](w04/SliderPuzzle/src/Solver.java) (Lockstep dual-`MinPQ` A\* search with grandparent pruning) |
| [`w05`](w05/README.md) | **Kd-Trees** | Support fast 2D orthogonal range search and nearest-neighbor search over a set of points in the unit square by partitioning space with an alternating-axis BST. | 2d-Trees, Balanced BSTs (Red-Black Tree baseline), Geometric Range Search, Nearest-Neighbor Pruning | • [PointSET.java](w05/KDTree/src/PointSET.java) (Red-Black `SET<Point2D>` brute force)<br>• [KdTree.java](w05/KDTree/src/KdTree.java) (2d-tree with `RectHV` pruning & query-side-first `nearest()`) |
| [`w06`](w06/README.md) | **Transition Week** | *No programming assignment.* Bridges Part I and Part II with hashing and symbol-table applications. | Hash Tables (Separate Chaining, Linear Probing), Symbol Table Applications | — |
| [`w07`](w07/README.md) | **WordNet** | Build a rooted semantic DAG of English noun synsets, compute shortest ancestral paths (SAP) between concepts, and identify semantic outcasts. | Directed Graphs (DAGs), Cycle Detection, Multi-Source BFS, Lowest Common Ancestor (LCA) | • [WordNet.java](w07/WordNet/src/WordNet.java) (Polysemous `HashMap`s + rooted DAG validation)<br>• [SAP.java](w07/WordNet/src/SAP.java) (Multi-source BFS LCA + symmetric query cache)<br>• [Outcast.java](w07/WordNet/src/Outcast.java) |
| [`w08`](w08/README.md) | **Seam Carving** | Perform content-aware image resizing by repeatedly finding and removing the lowest-energy vertical or horizontal pixel seam. | Topological Shortest Paths in Implicit DAGs, Dynamic Programming, Dual-Gradient Energy, Image Processing | • [SeamCarver.java](w08/SeamCarving/src/SeamCarver.java) (Dual-gradient energy, packed 24-bit `color2D`, lazy transposition, custom implicit-DAG `SeamFinder`, $O(H)$ local update) |
| [`w09`](w09/README.md) | **Baseball Elimination** | Determine mathematically which teams are eliminated from finishing first in their division and output a subset certificate of elimination. | Network Flow, Max-Flow / Min-Cut Reduction, Ford–Fulkerson Algorithm | • [BaseballElimination.java](w09/Baseball/src/BaseballElimination.java) (Trivial check + `FlowNetwork` reduction solved via `FordFulkerson` `inCut(v)` certificate) |
| [`w10`](w10/README.md) | **Boggle** | Find all valid dictionary words on an $M \times N$ Boggle board as fast as possible using prefix pruning during board traversal. | $R$-Way Tries (26-way), Backtracking DFS, Prefix Pruning, Graph Adjacency Optimization | • [BoggleSolver.java](w10/Boggle/src/BoggleSolver.java) (Custom 26-way `MyTrieSET`, precomputed `ADJ4X4`/`ADJ3X3`, `hasQ` fast-path)<br>• `BoggleSolver93P.java`, `BoggleSolverAlt.java` |
| [`w11`](w11/README.md) | **Burrows–Wheeler** | Implement the Burrows–Wheeler data compression pipeline combining cyclic suffix sorting, Move-to-Front encoding, and Huffman coding. | Burrows–Wheeler Transform (BWT), Circular Suffix Array, 3-Way String Quicksort, Key-Indexed Counting, Move-to-Front, Huffman Coding | • [CircularSuffixArray.java](w11/Burrows-Wheeler/src/CircularSuffixArray.java) (In-place 3-Way String Quicksort)<br>• [BurrowsWheeler.java](w11/Burrows-Wheeler/src/BurrowsWheeler.java) (BWT + $\Theta(n+R)$ `next[]` inverse)<br>• [MoveToFront.java](w11/Burrows-Wheeler/src/MoveToFront.java) |
| [`w12`](w12/README.md) | **Finale Week** | *No programming assignment.* Concludes Part II with theoretical computer science capstone topics. | Polynomial Reductions, Linear Programming (Simplex & Duality), $P$ vs. $NP$, `3-SAT`, $NP$-Completeness | — |

---

## 3. Algorithmic Topic Index

Quick reverse-lookup from algorithmic concepts and data structures to the corresponding assignment(s):

| Topic / Technique | Assignment(s) |
|:---|:---|
| **A\* Search & Admissible Heuristics** | [`w04` — Slider Puzzle](w04/README.md) |
| **Amortized Resizing Arrays & Doubly Linked Lists** | [`w02` — Queues](w02/README.md) |
| **Backtracking DFS & Prefix Pruning** | [`w10` — Boggle](w10/README.md) |
| **BFS (Multi-Source) & Shortest Ancestral Path / LCA** | [`w07` — WordNet](w07/README.md) |
| **Binary Heaps / Priority Queues (`MinPQ`)** | [`w04` — Slider Puzzle](w04/README.md) |
| **Data Compression (BWT, Move-to-Front, Huffman)** | [`w11` — Burrows–Wheeler](w11/README.md) |
| **Directed Acyclic Graphs (DAGs) & Cycle Detection** | [`w07` — WordNet](w07/README.md), [`w08` — Seam Carving](w08/README.md) |
| **Dynamic Programming / Implicit DAG Shortest Paths** | [`w08` — Seam Carving](w08/README.md) |
| **Geometric Search (2d-Trees, Range & Nearest-Neighbor)** | [`w05` — Kd-Trees](w05/README.md) |
| **Hash Tables & Symbol Table Applications** | [`w06` — Transition Week](w06/README.md) *(theory only)* |
| **Intractability ($P$ vs. $NP$, Reductions) & Linear Programming** | [`w12` — Finale Week](w12/README.md) *(theory only)* |
| **Key-Indexed Counting & Radix / String Sorting** | [`w11` — Burrows–Wheeler](w11/README.md) |
| **Max-Flow / Min-Cut & Ford–Fulkerson** | [`w09` — Baseball Elimination](w09/README.md) |
| **Monte Carlo Simulation** | [`w01` — Percolation](w01/README.md) |
| **Randomized Sampling & Shuffling** | [`w02` — Queues](w02/README.md) |
| **Sorting, Comparators & 3-Way String Quicksort** | [`w03` — Collinear Points](w03/README.md), [`w11` — Burrows–Wheeler](w11/README.md) |
| **Tries ($R$-Way Trie)** | [`w10` — Boggle](w10/README.md) |
| **Union-Find (Weighted Quick-Union)** | [`w01` — Percolation](w01/README.md) |

---

## Reference

- [Coursera — Algorithms, Part I, Princeton University](https://www.coursera.org/learn/algorithms-part1/home/info)
- [Coursera — Algorithms, Part II, Princeton University](https://www.coursera.org/learn/algorithms-part2/home/info)

---

Created on 2020-06-17 16:27:23

---
<p><sub><em>2026, Corto Inc</sub></em></p>
