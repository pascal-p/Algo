# Week 1: Union-Find, Analysis of Algorithms & Percolation

- **Course**: [Algorithms, Part I](../../README.md) — Princeton University (Coursera)
- **Week**: 1 of 6 (Part I)
- **Topics**: Dynamic Connectivity (`Union-Find`) & Scientific Performance Analysis (`Analysis of Algorithms`)
- **Programming Assignment**: [Percolation](../../Assignments/w01/README.md)
- **Final Score**: **100 / 100** (Correctness: `33/33`, Memory: `8/8`, Timing: `20/20`)

---

## 1. Course Curriculum & Lectures

### 1.1 Module 01 — Union-Find (`01 - Union-Find/`)

Models the **Dynamic Connectivity** problem on $N$ objects ($0 \dots N-1$) supporting two operations:
- `union(p, q)`: connect objects $p$ and $q$.
- `connected(p, q)` / `find(p)`: test whether $p$ and $q$ are in the same equivalence class (connected component).

| Lecture Video | Core Concepts Covered | Quiz Captures |
| :--- | :--- | :--- |
| `01_Dynamic_Connectivity.mp4` | Equivalence relations (reflexive, symmetric, transitive), connected components, `UF` API design | `01...01.png` |
| `02_Quick_Find.mp4` | **Quick-Find** (eager approach): flat component ID array `id[]`; $O(1)$ `find`, $\Theta(N)$ `union` ($O(N^2)$ for $N$ unions) | `02...01.png` |
| `03_Quick_Union.mp4` | **Quick-Union** (lazy approach): parent-link forest `id[i]`; worst-case tall trees $O(N)$ per `find`/`union` | `03...01.png`<br>`03...02.png` |
| `04_Improvments.mp4` | **Weighted Quick-Union** (link root of smaller tree to root of larger tree using `sz[]`; max depth $\le \lg N$) & **Path Compression**: $\Theta(N + M \lg^{\ast} N)$, inverse Ackermann $\alpha(N)$ | `04...01a.png`<br>`04...01b.png` |
| `05_Applications.mp4` | Percolation phase transition ($p^{\ast} \approx 0.592746$), Kruskal's MST, image processing, network connectivity | `05...01.png` |

#### Union-Find Algorithmic Complexity Summary

| Algorithm | Constructor | `union` | `find` / `connected` | Worst-Case $M$ Ops on $N$ Elements |
| :--- | :---: | :---: | :---: | :---: |
| **Quick-Find** | $\Theta(N)$ | $\Theta(N)$ | $\Theta(1)$ | $\Theta(MN)$ |
| **Quick-Union** | $\Theta(N)$ | $O(N)$ | $O(N)$ | $\Theta(MN)$ |
| **Weighted Quick-Union (WQU)** | $\Theta(N)$ | $O(\lg N)$ | $O(\lg N)$ | $\Theta(N + M \lg N)$ |
| **WQU + Path Compression** | $\Theta(N)$ | $O(\alpha(N))$ | $O(\alpha(N))$ | $\Theta(N + M \alpha(N))$ |

---

### 1.2 Module 02 — Analysis of Algorithms (`02 - Analysis_of_Algorithms/`)

Introduces the scientific method for measuring and predicting program performance and memory footprint.

| Lecture Video | Core Concepts Covered | Quiz Captures |
| :--- | :--- | :--- |
| `01_Intro.mp4` | Why analyze algorithms? Predicting performance and comparing competing approaches | `01...01.png` |
| `02_Observations.mp4` | 3-Sum problem ($O(N^3)$ brute force), empirical timing (`Stopwatch`), power-law $T(N) = a N^b$, doubling hypothesis ($\lg(T(2N)/T(N)) = b$) | `02...01a.png`<br>`02...01b.png` |
| `03_Math_Models.mp4` | Donald Knuth's framework: cost of basic operations $\times$ frequency counts, tilde notation ($\sim f(N)$ drops lower-order terms) | `03...01.png` |
| `04_Order_of_Growth_Classifications.mp4` | $1, \lg N, N, N \lg N, N^2, N^3, 2^N$; Binary Search ($\Theta(\lg N)$); $O(N^2 \lg N)$ 3-Sum via sorting + binary search | `04...01.png` |
| `05_Theory_of_Algorithms.mp4` | Best / Worst / Average case; asymptotic notations: $\Theta$ (tight bound), $O$ (upper bound), $\Omega$ (lower bound) | `05...01.png` |
| `06_Memory.mp4` | 64-bit Java memory model: 16-byte object header, 8-byte references, 8-byte padding alignment, array overhead (24 bytes + elements) | `06...01.png` |

#### Asymptotic Notation Reference

| Notation | Name | Definition & Usage |
| :--- | :--- | :--- |
| $\sim g(N)$ | **Tilde** | $f(N) \sim g(N) \iff \lim_{N \to \infty} f(N)/g(N) = 1$; keeps the leading term and constant factor, drops lower-order terms (approximate cost model). |
| $O(g(N))$ | **Big-Oh** | Asymptotic **upper bound**: $\exists\, c > 0, N_0$ such that $f(N) \le c \cdot g(N)$ for all $N \ge N_0$ (worst-case guarantee). |
| $\Omega(g(N))$ | **Big-Omega** | Asymptotic **lower bound**: $\exists\, c > 0, N_0$ such that $f(N) \ge c \cdot g(N)$ for all $N \ge N_0$ (best-case or problem lower bound). |
| $\Theta(g(N))$ | **Big-Theta** | Asymptotic **tight bound**: both $O(g(N))$ and $\Omega(g(N))$ (exact order of growth up to constant factors). |
| $\lg N$ | **Binary Log** | Shorthand for $\log_2 N$. |
| $\lg^{\ast} N$ | **Iterated Log** | Number of times $\lg$ must be applied to reach $\le 1$ ($\le 5$ for all $N \le 2^{65536}$). |
| $\alpha(N)$ | **Inverse Ackermann** | Extremely slow-growing function appearing in WQU + path compression ($\le 5$ for all practical $N$). |

---

### 1.3 Local Course Resources

- **Lecture Slides**:
  - `w1_15UnionFind.pdf` — Full slide deck for Union-Find
  - `w1_14Analysis_of_Algorithms.pdf` — Full slide deck for Analysis of Algorithms
- **Supplementary Course Notes (`../Resources/`)**:
  - `cm02-percolation-prep.pdf` — Precept preparation notes specifically for the Percolation assignment
  - `Testing_and_Debugging.pdf` & `ExceptionHandling.pdf`

---

## 2. Programming Assignment: Percolation

- **Assignment Directory**: [../../Assignments/w01/](../../Assignments/w01/)
- **Official Spec & FAQ**: [README.md](../../Assignments/w01/README.md) | [FAQ_Percolation.md](../../Assignments/w01/FAQ_Percolation.md)
- **Starter Archive**: `percolation.zip`

### 2.1 Problem Statement & Required API

Estimate the **percolation threshold** $p^{\ast} \approx 0.592746$ of an $n \times n$ grid using **Monte Carlo simulation**:
- Each site $(\text{row}, \text{col})$ with $1 \le \text{row}, \text{col} \le n$ starts **blocked**.
- A site is **full** if it is open and connected to an open site in the top row ($\text{row} = 1$) via a chain of orthogonally adjacent (up, down, left, right) open sites.
- The system **percolates** if there is a full site in the bottom row ($\text{row} = n$).

#### Prescribed Public APIs

```java
public class Percolation {
    public Percolation(int n)                // creates n-by-n grid, with all sites initially blocked (throws IllegalArgumentException if n <= 0)
    public void open(int row, int col)       // opens the site (row, col) if it is not open already
    public boolean isOpen(int row, int col)  // is the site (row, col) open?
    public boolean isFull(int row, int col)  // is the site (row, col) full?
    public int numberOfOpenSites()           // returns the number of open sites
    public boolean percolates()              // does the system percolate?
}

public class PercolationStats {
    public PercolationStats(int n, int trials) // perform independent trials on an n-by-n grid (throws IllegalArgumentException if n <= 0 or trials <= 0)
    public double mean()                       // sample mean of percolation threshold
    public double stddev()                     // sample standard deviation of percolation threshold
    public double confidenceLo()               // low endpoint of 95% confidence interval: mean - 1.96 * s / sqrt(T)
    public double confidenceHi()               // high endpoint of 95% confidence interval: mean + 1.96 * s / sqrt(T)
}
```

- **Performance Requirement**: Constructor must take $O(n^2)$ time; `open`, `isOpen`, `isFull`, `numberOfOpenSites`, and `percolates` must make a **constant number** ($O(1)$) **of calls** to union-find methods (`union`, `find`, `connected`).

---

## 3. Codebase & Dependency Mapping (Starter vs. `algs4.jar` vs. Your Implementation)

### 3.1 Provided in Starter `percolation.zip`

| File / Directory | Purpose |
| :--- | :--- |
| `PercolationVisualizer.java` | Reads a grid input file (`res/*.txt`), opens sites sequentially, and renders full (light blue), open (white), and blocked (black) sites using `StdDraw`. |
| `InteractivePercolationVisualizer.java` | Interactive GUI client that opens sites on mouse click and displays percolation status. |
| `res/*.txt` | 24 test grids (`input1.txt`, `input1-no.txt`, `input2.txt`, `input8-dups.txt`, `input20.txt`, `input50.txt`, `heart25.txt`, `greeting57.txt`, `sedgewick60.txt`, `wayne98.txt`, `snake13.txt`, `snake101.txt`, `jerry47.txt`, `java60.txt`). |

### 3.2 External Dependencies from `algs4.jar` (`edu.princeton.cs.algs4`)

| Imported Class | Used In | Exact Methods Called | Category for Rust Port |
| :--- | :--- | :--- | :--- |
| `WeightedQuickUnionUF` | `Percolation.java` | `new WeightedQuickUnionUF(int n)`, `union(int p, int q)`, `connected(int p, int q)` | **Must implement in Rust** (`algs4_rs::uf::WeightedQuickUnionUF`) |
| `StdRandom` | `PercolationStats.java` | `StdRandom.uniform(int a, int b)` (random integer in $[a, b)$) | **Lightweight PRNG helper in Rust** |
| `StdStats` | `PercolationStats.java` | `StdStats.mean(double[] a)`, `StdStats.stddev(double[] a)` | **10-line floating-point slice functions in Rust** |
| `In` | `TestPercolation.java`, `PercolationVisualizer.java` | `new In(String filename)`, `readInt()`, `isEmpty()` | Replaced by `std::fs::read_to_string` + `.split_whitespace()` |
| `StdDraw`, `StdOut` | Visualizers only | GUI drawing & stdout | Not needed for headless Rust library/test runner |

### 3.3 Your Implemented Solution

1. **[Percolation.java](../../Assignments/w01/percolation/Percolation.java)** (145 lines):
   - **Grid State**: `boolean[][] site` ($n \times n$ matrix tracking open vs. blocked sites) and `int numOpenSites`.
   - **1D Coordinate Mapping**: `coordPos(row, col)` maps 1-based `(row, col)` to 1-based index `(row - 1) * sz + col` in $[1, n^2]$.
   - **Virtual Top & Bottom Sites + Dual Union-Find (Backwash Fix)**:
     - `ufTb = new WeightedQuickUnionUF(n * n + 2)`: includes **virtual top site `0`** (pre-connected in constructor to top row indices $1 \dots n$) and **virtual bottom site `n * n + 1`** (pre-connected to bottom row indices $n^2 - n + 1 \dots n^2$). Used by `percolates()` via `ufTb.connected(0, sz * sz + 1)` (with an explicit `sz == 1` guard `if (this.sz == 1) return this.isOpen(1, 1);`).
     - `ufT = new WeightedQuickUnionUF(n * n + 1)`: includes **only virtual top site `0`** (no virtual bottom site). Used by `isFull(row, col)` via `isOpen(row, col) && ufT.connected(coordPos(row, col), 0)`.
   - **Opening a Site**: Validates coordinates via `checkCoord`, flips `site[row - 1][col - 1] = true`, increments `numOpenSites`, and calls `updateUf` (`ufTb.union` + `ufT.union`) for up to 4 open orthogonal neighbors.
2. **[PercolationStats.java](../../Assignments/w01/percolation/PercolationStats.java)** (86 lines):
   - Runs `trials` independent Monte Carlo simulations in the constructor, recording the threshold fraction `numberOfOpenSites() / (n * n)` in `double[] statOpenSites`.
   - Computes `mean()`, `stddev()`, `confidenceLo()`, and `confidenceHi()` ($\mathrm{CI}_{95} = 1.96$), caching `mu` and `stdev` via `checkPreq()`.
3. **`TestPercolation.java`** (43 lines — Custom Headless Test Runner):
   - Reads any `res/*.txt` file, opens all listed sites, and asserts `!perc.percolates()` for `*-no.txt`, `greeting57.txt`, and `heart25.txt`, and `perc.percolates()` for all positive test files.

---

## 4. Engineering Notes & Iteration Journey (from `notes.org`)

Your `notes.org` (2,873 lines) documents the progression from **83%** $\rightarrow$ **90%** $\rightarrow$ **100%** and a deep dive into the **Backwash Problem**:

- **The Backwash Problem**:
  - When using a single `WeightedQuickUnionUF` with both a virtual top (`0`) and virtual bottom (`n^2 + 1`), as soon as the system percolates, the virtual top and virtual bottom become connected. Consequently, *any* open site connected to the bottom row (even if isolated from the top) has a path through the virtual bottom site to the virtual top site, causing `isFull()` to return a false positive ("backwash").
- **Submission Progression**:
  - **Submission 1 (`83%`)**: `PercolationStats` simulation loop was initially inside `main()` instead of the constructor; `n = 1` corner case failed `percolates()` because virtual top and bottom were pre-connected in the constructor before `(1, 1)` was opened.
  - **Submissions 3–4 (`90%`)**: Moved simulation loop into `PercolationStats` constructor (confirmed by git commit `7622784: w1: Move main loop from main (method) to constructor instead`), cleaned up PMD/Checkstyle warnings, passed `8/8` memory tests.
  - **Submission 13 (`100%`)**: Added the dual `WeightedQuickUnionUF` (`ufTb` and `ufT`) and the `if (this.sz == 1) return this.isOpen(1, 1);` check, achieving `33/33` correctness, `8/8` memory, and `20/20` timing ($n = 4096$ solved in $4.11\text{ s}$ with $6.7 \times 10^7$ UF operations).
- **Alternative Single-WQUF Design (Tarjan's Canonical Root Bitmask)**:
  - Documented in `notes.org` (citing Robert Tarjan's COS 226 precept notes `15UnionFind-Tarjan.pdf`): instead of maintaining two `WeightedQuickUnionUF` instances (which doubles UF memory and union calls), use **one** `WeightedQuickUnionUF(n * n)` with **no virtual sites** and a flat `u8` status array `status[n * n]` storing 3 bitflags per site/root:
    - `0b001` (`OPEN`), `0b010` (`CONNECTED_TO_TOP`), `0b100` (`CONNECTED_TO_BOTTOM`).
    - On `open(r, c)`, union `(r, c)` with open neighbors, OR their old root statuses together, and store the combined status at the new canonical root `uf.find(idx)`. If the new root's status equals `0b111`, set `percolates = true`.

---

## 5. Rust (`std`) Re-Implementation Blueprint

1. **Shared `algs4_rs` Components to Build First**:
   - `WeightedQuickUnionUF`: `parent: Vec<usize>`, `size: Vec<usize>`, `count: usize`. Implement **path halving** (`parent[i] = parent[parent[i]]`) inside `find(&mut self, mut p: usize) -> usize`.
   - `StdRandom` & `StdStats`: Small Xorshift64/PCG32 struct for `uniform_range(0..n)` and slice functions `mean(&[f64])` / `stddev(&[f64])`.
2. **Data Layout Improvement in Rust**:
   - Replace Java's `boolean[][] site` (which allocates $n + 1$ heap objects in Java) with a flat 1D `Vec<u8>` of length $n^2$.
   - Implement **both** or choose **Tarjan's single-WQUF + 3-bit canonical root flags (`u8`)** so your Rust `Percolation` uses only a single `WeightedQuickUnionUF` and zero virtual-site edge cases for $n = 1$.
3. **Automated Cargo Tests**:
   - Port `TestPercolation.java` into a `#[test]` iterating over all 24 grid files in `Assignments/w01/percolation/res/*.txt`.
