# Week 2 (Part II): Minimum Spanning Trees, Shortest Paths & Seam Carving

- **Course**: [Algorithms, Part II](../../README.md) — Princeton University (Coursera)
- **Week**: 2 of 6 (Part II — Overall Week 8)
- **Topics**: Edge-Weighted Graphs (`Greedy MST Cut Property`, `Kruskal's Algorithm`, `Prim's Lazy & Eager Algorithms`) & Edge-Weighted Digraphs (`Shortest-Path Optimality`, `Dijkstra's Algorithm`, `Topological Sort AcyclicSP on DAGs`, `Bellman-Ford & Negative Cycles / Arbitrage`)
- **Programming Assignment**: [Seam Carving](../../Assignments/w08/) (`Assign -> ../../Assignments/w08/`)
- **Final Score**: **100 / 100** (Correctness: `33/33`, Memory: `6/6`, Timing: `18/17` with bonus — see `Assign2_SeamCarving_2020-06-02.png`)

---

## 1. Course Curriculum & Lectures

### 1.1 Module 01 — Minimum Spanning Trees (`01 - Minimum Spanning Trees/`)

Finds a minimum-weight spanning tree ($V - 1$ edges connecting all $V$ vertices with no cycles) in an undirected `EdgeWeightedGraph`.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Introduction to MSTs**: Spanning tree properties, network design, single-link clustering | `01_01.png` |
| `02.mp4` | `02.txt` | **Greedy Algorithm & Cut Property**: Given any cut partitioning vertices into two sets, the crossing edge of strictly minimum weight is **guaranteed** to belong to the MST | `02_01a.png`, `02_01b.png`, `02_01c.png` |
| `03.mp4` | `03.txt` | **Edge-Weighted Graph API**: `Edge(int v, int w, double weight)` (`either()`, `other(v)`, `compareTo`) and `EdgeWeightedGraph` (`Bag<Edge>[] adj`) | `03_01.png` |
| `04.mp4` | `04.txt` | **Kruskal's Algorithm**: Consider edges in ascending weight order via `MinPQ<Edge>`; add edge $v\text{--}w$ unless it creates a cycle (tested in $O(\alpha(V))$ using `UF` from Part I Week 1!). Runs in $O(E \log E)$ time and $O(E + V)$ space | `04_01.png` |
| `05.mp4` | `05.txt` | **Prim's Algorithm**: Grow a single tree $T$ from vertex 0: **Lazy Prim** ($O(E \log E)$ time, $O(E)$ space using `MinPQ<Edge>`) vs. **Eager Prim** ($O(E \log V)$ time, $O(V)$ space using an indexed priority queue `IndexMinPQ<Double>` keeping only the single shortest crossing edge per non-tree vertex $w$) | `05_01a.png`, `05_02a.png`, `05_03.png` |
| `06.mp4` | `06.txt` | **MST Context**: Chazelle's $O(E \alpha(E, V))$ deterministic bound, Karger-Klein-Tarjan randomized $O(E)$ linear-time MST, Euclidean MST via 2D Delaunay triangulation, $k$-clustering via stopping Kruskal early | `06_01.png`, `2020-05-26 Interview Questions MST.png` |

---

### 1.2 Module 02 — Shortest Paths (`02 - Shortest Paths/`)

Solves the single-source shortest-paths problem in an `EdgeWeightedDigraph` via edge relaxation.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Shortest Paths APIs**: `DirectedEdge(v, w, weight)`, `EdgeWeightedDigraph`, shortest-paths tree (`distTo[v]`, `edgeTo[v]`) | `01_01.png` |
| `02.mp4` | `02.txt` | **Shortest-Path Properties**: **Edge Relaxation** (`if (distTo[w] > distTo[v] + e.weight()) { distTo[w] = distTo[v] + e.weight(); edgeTo[w] = e; }`); optimality conditions | `02_01.png` |
| `03.mp4` | `03.txt` | **Dijkstra's Algorithm** (non-negative weights): Relax vertices in increasing order of `distTo[v]` using `IndexMinPQ<Double>` (`insert` / `decreaseKey`) in $O(E \log V)$ time | `03_01.png` |
| `04.mp4` | `04.txt` | **Edge-Weighted DAGs (`AcyclicSP`)**: Relax vertices in **topological order** in **$\Theta(E + V)$ linear time** — handles negative edge weights, Longest Paths (`AcyclicLP` by negating weights) for **Critical Path Method (CPM)** parallel job scheduling, and **Seam Carving**! | `04_01.png` |
| `05.mp4` | `05.txt` | **Negative Weights (`Bellman-Ford`)**: $V$ passes relaxing all $E$ edges in $O(EV)$ time (or queue-based SPFA keeping only vertices whose `distTo` changed in the previous pass); negative cycle detection for **currency arbitrage** (maximizing $\prod r_{ij}$ by finding a negative cycle in $-\ln r_{ij}$) | `05_01.png`, `2020-05-26 Interview Questions Shortest Paths.png` |

#### Shortest-Paths Algorithms Summary

| Algorithm | Restriction | Typical Time | Worst-Case Time | Extra Space |
| :--- | :--- | :---: | :---: | :---: |
| **Topological Sort (`AcyclicSP`)** | **No directed cycles (DAG)** | $E + V$ | $E + V$ | $V$ |
| **Dijkstra (Binary Heap `IndexMinPQ`)** | **No negative weights** | $E \log V$ | $E \log V$ | $V$ |
| **Bellman-Ford (Standard)** | No negative cycles | $E V$ | $E V$ | $V$ |
| **Bellman-Ford (Queue-Based)** | No negative cycles | $E + V$ | $E V$ | $V$ |

---

### 1.3 Local Course Resources

- **Lecture Slides**:
  - `43_Minimum_Spanning_Trees.pdf`
  - `44_Shortest_Paths.pdf`
- **Supplementary Course Notes (`../../Algorithms - Part 1/Resources/`)**:
  - `cm16-GreedyGraphs.pdf` — Precept notes on Greedy Graph Algorithms (MST & Shortest Paths)
- **Interview Questions**:
  - `2020-05-26 Interview Questions MST.png` (Bottleneck minimum spanning tree, Is an edge in a MST, Minimum-weight feedback edge set)
  - `2020-05-26 Interview Questions Shortest Paths.png` (Monotonic shortest path, Second shortest path, Shortest path with one skippable edge)

---

## 2. Programming Assignment: Seam Carving

- **Assignment Directory**: [../../Assignments/w08/](../../Assignments/w08/) (symlinked via `Assignment`)
- **Official Spec & FAQ**: [README.md](../../Assignments/w08/README.md) | [FAQ_SeamCarving.md](../../Assignments/w08/FAQ_SeamCarving.md)
- **Starter Archive**: `seam.zip`

### 2.1 Problem Statement & Required API

**Seam Carving** (Avidan & Shamir) is a content-aware image resizing technique that removes the lowest-energy connected vertical or horizontal path of pixels (a *seam*):

1. **Dual-Gradient Energy Function**:
   - Border pixels ($x = 0, x = W - 1, y = 0, y = H - 1$) have fixed energy **$1000.0$**.
   - Interior pixel $(x, y)$ has energy $\sqrt{\Delta_x^2(x, y) + \Delta_y^2(x, y)}$, where:
     $$\Delta_x^2(x, y) = R_x^2 + G_x^2 + B_x^2 \quad\text{between }(x+1, y)\text{ and }(x-1, y)$$
     $$\Delta_y^2(x, y) = R_y^2 + G_y^2 + B_y^2 \quad\text{between }(x, y+1)\text{ and }(x, y-1)$$
2. **Seam Identification (Shortest Path in an Implicit Acyclic Pixel Grid)**:
   - A vertical seam is an array of $H$ column indices `seam[0..H-1]` with $|seam[y] - seam[y-1]| \le 1$ minimizing $\sum_{y=0}^{H-1} \text{energy}(seam[y], y)$.
3. **Seam Removal**:
   - `removeVerticalSeam(int[] seam)` and `removeHorizontalSeam(int[] seam)` validate the seam and shrink the image dimensions by 1 pixel.

---

## 3. Codebase & Dependency Mapping (Starter vs. `algs4.jar` vs. Your Implementation)

### 3.1 Provided in Starter `seam.zip`

| File / Directory | Purpose |
| :--- | :--- |
| `PrintEnergy.java` | Prints the dual-gradient energy matrix of an input image to stdout. |
| `PrintSeams.java` | Prints the vertical and horizontal minimum-energy seams and total energy, matching the golden `.printseams.txt` files in `res/`! |
| `ResizeDemo.java` | Benchmarks removing $K$ vertical and $M$ horizontal seams using `Stopwatch`. |
| `SCUtility.java`, `ShowEnergy.java`, `ShowSeams.java` | Visualizers converting energy arrays into grayscale/red-overlay `Picture`s. |
| `res/` | 62 test images (`3x4.png`, `6x5.png`, `7x10.png`, `12x10.png`, `HJocean.png`, `chameleon.png`, `diagonals.png`, `stripes.png`) **plus golden expected outputs (`*.printseams.txt`)**! |

### 3.2 External Dependencies (`algs4.jar`)

| Imported Class | Used In | Exact Methods Called | Category for Rust Port |
| :--- | :--- | :--- | :--- |
| `Picture` | `SeamCarver.java` & test clients | `new Picture(width, height)`, `width()`, `height()`, `getRGB(col, row)`, `setRGB(col, row, rgb)` | **Must implement in Rust** (`algs4_rs::picture::Picture` 2D `u32` RGB matrix) |
| `Stack<Integer>` | `SeamCarver.java` | `new Stack<>()`, `push(v)` (for DFS postorder & backtracking `edgeTo`) | Replaced by `std::vec::Vec<usize>` |

*Key Insight for Rust*: **`SeamCarver.java` does NOT import `EdgeWeightedDigraph`, `DirectedEdge`, or `AcyclicSP` from `algs4.jar`!** Instead, you implemented the DAG shortest-path relaxation directly over flat 1D arrays (`int[] edgeTo`, `double[] distTo`) inside the inner class `SeamFinder`.

### 3.3 Your Implemented Solution

1. **[SeamCarver.java](../../Assignments/w08/SeamCarving/src/SeamCarver.java)** (397 lines):
   - **Packed RGB & Cached Energy Matrices**:
     - Extracts `int[][] color2D` via `picture.getRGB(c, r)` (where `R = (rgb >> 16) & 0xFF`, `G = (rgb >> 8) & 0xFF`, `B = rgb & 0xFF`) and `double[][] energy2D` in the constructor, never mutating the caller's `Picture`.
     - Reconstructs a fresh `Picture` only when `picture()` is called.
   - **Lazy Matrix Transposition (`boolean transpose`)**:
     - `findHorizontalSeam()` and `removeHorizontalSeam()` flip `transpose()` so that horizontal operations reuse the exact vertical `SeamFinder` and `removeSeamAndReCalcEnergy` code!
     - Avoids redundant back-and-forth transpositions when multiple horizontal seam removals are called consecutively (`removeHorizontalSeam` leaves `transpose = true` until a vertical operation or `picture()` is requested!).
   - **Fast Row Shifting & Local Energy Update**:
     - `removeSeam(int[] seam)` uses `System.arraycopy` to shift only the tail of each row `[c + 1 .. width)` left by 1.
     - `reCalcEnergy(int[] seam)` only recalculates `energy2D[r][c - 1]` and `energy2D[r][c]` along the removed seam in $O(H)$ time instead of recomputing the entire $W \times H$ energy matrix!
   - **Inner `SeamFinder` Class**:
     - Computes topological order on the implicit $H \times W$ pixel DAG via 3-color DFS (`topologicalOrder`), relaxes the $\le 3$ downward neighbors `(col - 1, row + 1)`, `(col, row + 1)`, `(col + 1, row + 1)`, and backtracks from the minimum-distance pixel in the bottom row via `edgeTo[]`.
2. **Evolution Backups (`SeamCarver*.BAK`)**:
   - `SeamCarver-20200531.java.BAK`, `SeamCarver-20200601-RAW.java.BAK`, `SeamCarver-refactored.java.BAK`: Document the refactoring from explicit `Color` object allocations (`picture.get(c, r)`) to packed `int` `getRGB(c, r)` and lazy transposition.

---

## 4. Engineering Notes & Iteration Journey (from `notes.org`)

Your `notes.org` (6,682 lines) tracks 12 submissions (`74%` $\rightarrow$ `85%` $\rightarrow$ `94%` $\rightarrow$ `100%` with **18/17 timing bonus**):

- **Row/Column `(x, y)` vs `[row][col]` Indexing (`74%` $\rightarrow$ `94%`)**:
  - `Picture` uses `(col, row)` = `(x, y)` indexing, whereas Java 2D arrays `color2D[r][c]` use `[row][col]` = `[y][x]`. Carefully separating `checkX`/`checkY` when `transpose == true` vs `false` resolved asymmetric $W \ne H$ test failures.
- **Lazy Transposition + Local Energy Update + `getRGB` (`94%` $\rightarrow$ `100%` + Timing Bonus `18/17`)**:
  - Using packed 32-bit `int` RGB values (`getRGB`), `System.arraycopy` row compaction, $O(H)$ local energy updates (`reCalcEnergy`), and lazy transposition earned the extra-credit timing bonus (`18/17 tests passed`).

---

## 5. Rust (`std`) Re-Implementation Blueprint

1. **Row-Order Dynamic Programming Without DFS**:
   - In `SeamCarver.java`, `SeamFinder` runs a recursive DFS (`topologicalOrder`) to topologically sort the pixel grid.
   - Because edges in the vertical pixel DAG **only go from `row` to `row + 1`**, **row-major order (`for row in 0..height-1 { for col in 0..width { ... } }`) is ALREADY a valid topological order!**
   - In Rust, iterating row-by-row directly eliminates `topologicalOrder()`, the `state[]` array, the `Stack`, and recursion stack frames—cutting `find_vertical_seam` time and memory by over $50\%$!
2. **Testing Against `.printseams.txt` Golden Files in Pure Rust `std`**:
   - Every `.printseams.txt` file in `Algo_Assign/w8/SeamCarving/res/` contains the exact RGB hex values (`#RRGGBB`) of the input image in its header comments or energy matrix, plus the exact expected vertical and horizontal seam indices and total energy! You can parse these golden text files in Rust `cargo test` with zero external image crates, or include a tiny 30-line PNG/PPM reader.
