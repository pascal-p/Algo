# Princeton Algorithms — Programming Assignments (Part I & Part II)

- **Author**: Pascal P
- **Original Java Completion**: Jan–Mar 2020 (Part I), May–Jun 2020 (Part II)
- **Progress**: Java **10 / 10** (100%) | Rust (`std`-only) **0 / 10**

## Synopsis

This repository contains the specifications, FAQs, notes, and completed Java implementations for the Coursera specialization from Princeton University (Robert Sedgewick & Kevin Wayne):
- [Algorithms, Part I](https://www.coursera.org/learn/algorithms-part1/home/welcome)
- [Algorithms, Part II](https://www.coursera.org/learn/algorithms-part2/home/welcome)

---

## 1. Weekly Assignments & Completion Status

| Course | Week | Assignment (Spec) | FAQ | Java Status | Rust Re-Impl |
|:---|:---:|:---|:---|:---:|:---:|
| **Part I** | `w01` | [Progr. Assign. 1: Percolation](w01/README.md) | [FAQ](w01/FAQ_Percolation.md) | Done (100%) | `[ ]` Todo |
| **Part I** | `w02` | [Progr. Assign. 2: Queues](w02/README.md) | [FAQ](w02/FAQ_Queues.md) | Done (100%) | `[ ]` Todo |
| **Part I** | `w03` | [Progr. Assign. 3: Collinear Points](w03/README.md) | [FAQ](w03/FAQ_Collinear_Points.md) | Done (100%) | `[ ]` Todo |
| **Part I** | `w04` | [Progr. Assign. 4: Slider Puzzle (8-Puzzle)](w04/README.md) | [FAQ](w04/FAQ_Slider_Puzzle.md) | Done (100%) | `[ ]` Todo |
| **Part I** | `w05` | [Progr. Assign. 5: Kd-Trees](w05/README.md) | [FAQ](w05/FAQ_KD_Trees.md) | Done (100%) | `[ ]` Todo |
| **Transition** | `w06` | [Week 6: Transition Week (no assignment)](w06/README.md) | — | — | — |
| **Part II** | `w07` | [Progr. Assign. 1: WordNet](w07/README.md) | [FAQ](w07/FAQ_WordNet.md) | Done (100%) | `[ ]` Todo |
| **Part II** | `w08` | [Progr. Assign. 2: Seam Carving](w08/README.md) | [FAQ](w08/FAQ_SeamCarving.md) | Done (100% + Bonus) | `[ ]` Todo |
| **Part II** | `w09` | [Progr. Assign. 3: Baseball Elimination](w09/README.md) | [FAQ](w09/FAQ_Baseball_Elimination.md) | Done (100%) | `[ ]` Todo |
| **Part II** | `w10` | [Progr. Assign. 4: Boggle](w10/README.md) | [FAQ](w10/FAQ_Boggle.md) | Done (100%) | `[ ]` Todo |
| **Part II** | `w11` | [Progr. Assign. 5: Burrows–Wheeler](w11/README.md) | [FAQ](w11/FAQ_Burrows-Wheeler.md) | Done (100%) | `[ ]` Todo |

---

## 2. High-Level Summaries & Topics Covered

| Week | Assignment | What It Is About | Core Algorithms & Topics |
|:---:|:---|:---|:---|
| [`w01`](w01/README.md) | **Percolation** | Model an $n \times n$ grid percolation system and estimate the percolation threshold $p^*$ via Monte Carlo simulation while avoiding virtual-bottom backwash. | Union-Find (`WeightedQuickUnionUF`), Dynamic Connectivity, Monte Carlo Simulation |
| [`w02`](w02/README.md) | **Queues** | Implement a generic double-ended queue (`Deque`) and a uniform-random removal queue (`RandomizedQueue`) with strict worst-case / amortized time and memory bounds. | Doubly Linked Lists, Amortized Resizing Arrays, Generics & Iterators, Knuth/Fisher–Yates Shuffle |
| [`w03`](w03/README.md) | **Collinear Points** | Recognize all maximal line segments connecting 4 or more collinear points in a 2D plane using both a brute-force check and a fast slope-sorting algorithm. | Mergesort / Quicksort, Custom `Comparable` & `Comparator`, Polar/Slope Sorting, IEEE-754 Edge Cases |
| [`w04`](w04/README.md) | **Slider Puzzle (8-Puzzle)** | Find the shortest sequence of moves to solve an $n \times n$ sliding tile board and detect unsolvable configurations via parallel twin-board search. | A\* Search, Binary Heap / Priority Queue (`MinPQ`), Admissible Heuristics (Hamming & Manhattan), Game Trees |
| [`w05`](w05/README.md) | **Kd-Trees** | Support fast 2D orthogonal range search and nearest-neighbor search over a set of points in the unit square by partitioning space with an alternating-axis BST. | 2d-Trees, Balanced BSTs (Red-Black Tree baseline), Geometric Range Search, Nearest-Neighbor Pruning |
| [`w06`](w06/README.md) | **Transition Week** | *No programming assignment.* Bridges Part I and Part II with hashing and symbol-table applications. | Hash Tables (Separate Chaining, Linear Probing), Symbol Table Applications |
| [`w07`](w07/README.md) | **WordNet** | Build a rooted semantic DAG of English noun synsets, compute shortest ancestral paths (SAP) between concepts, and identify semantic outcasts. | Directed Graphs (DAGs), Cycle Detection, Multi-Source BFS, Lowest Common Ancestor (LCA) |
| [`w08`](w08/README.md) | **Seam Carving** | Perform content-aware image resizing by repeatedly finding and removing the lowest-energy vertical or horizontal pixel seam. | Topological Shortest Paths in Implicit DAGs, Dynamic Programming, Dual-Gradient Energy, Image Processing |
| [`w09`](w09/README.md) | **Baseball Elimination** | Determine mathematically which teams are eliminated from finishing first in their division and output a subset certificate of elimination. | Network Flow, Max-Flow / Min-Cut Reduction, Ford–Fulkerson Algorithm |
| [`w10`](w10/README.md) | **Boggle** | Find all valid dictionary words on an $M \times N$ Boggle board as fast as possible using prefix pruning during board traversal. | $R$-Way Tries (26-way), Backtracking DFS, Prefix Pruning, Graph Adjacency Optimization |
| [`w11`](w11/README.md) | **Burrows–Wheeler** | Implement the Burrows–Wheeler data compression pipeline combining cyclic suffix sorting, Move-to-Front encoding, and Huffman coding. | Burrows–Wheeler Transform (BWT), Circular Suffix Array, 3-Way String Quicksort, Key-Indexed Counting, Move-to-Front, Huffman Coding |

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
