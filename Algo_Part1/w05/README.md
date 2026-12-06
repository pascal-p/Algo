# Week 5: Balanced Search Trees, Geometric Applications of BSTs & Kd-Trees

- **Course**: [Algorithms, Part I](../../README.md) — Princeton University (Coursera)
- **Week**: 5 of 6 (Part I)
- **Topics**: Balanced Search Trees (`2-3 Search Trees`, `Left-Leaning Red-Black BSTs`, `B-Trees`) & Geometric Search (`1D Range Search`, `Sweep-Line Orthogonal Segment Intersection`, `Kd-Trees`, `Interval Search Trees`, `Rectangle Intersection`)
- **Programming Assignment**: [Kd-Trees](../../Assignments/w05/) (`Assign -> ../../Algo_Assign/w5`)
- **Final Score**: **100 / 100** (Correctness: `35/35`, Memory: `16/16`, Timing: `42/42`)

---

## 1. Course Curriculum & Lectures

### 1.1 Module 01 — Balanced Search Trees (`01 - Balanced Search Trees/`)

Eliminates the $O(N)$ worst-case height of standard BSTs by guaranteeing $\Theta(\lg N)$ height for all insertion/search sequences.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **2-3 Search Trees**: Perfect balance invariant (every root-to-null path has equal length); 2-nodes (1 key, 2 children) and 3-nodes (2 keys, 3 children); bottom-up insertion via temporary 4-node splitting; height between $\log_3 N \approx 0.631 \lg N$ and $\lg N$ | `01_01a.png`, `01_01b.png` |
| `02.mp4` | `02.txt` | **Left-Leaning Red-Black BSTs (LLRB)**: 1-to-1 isometric encoding of 2-3 trees as standard BSTs with red internal left links representing 3-nodes; three local operations (`rotateLeft`, `rotateRight`, `flipColors`) maintain invariants in $O(1)$ per level; height $\le 2 \lg N$ in worst case ($\approx 1.00 \lg N$ average) | `02_01a.png`, `02_01b.png`, `02_01c.png`, `02_01d.png` |
| `03.mp4` | `03.txt` | **B-Trees**: Generalizing 2-3 trees to $M$-way search trees ($M/2$ to $M-1$ keys per page node) to minimize disk/SSD I/O probes ($\le \log_{M/2} N \approx 4$ probes for billions of keys when $M = 1024$) | `03_01.png`, `Interview Questions Balanced Search Trees (ungraded) Coursera.png` |

---

### 1.2 Module 02 — Geometric Applications of BSTs (`02 - Geometric Applications of BSTs/`)

Extends ordered symbol tables to 1D and 2D spatial queries (points, intervals, and axis-aligned rectangles).

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **1D Range Search**: `size(lo, hi)` in $O(\lg N)$ via `rank(hi) - rank(lo) + (contains(hi) ? 1 : 0)`; `range(lo, hi)` in $O(R + \lg N)$ where $R$ is the number of matching keys | `01_01.png` |
| `02.mp4` | `02.txt` | **Orthogonal Line Segment Intersection**: Bentley-Ottmann **Sweep-Line** algorithm reducing 2D segment intersection from $O(N^2)$ to $O(N \log N + R)$ using a `MinPQ` of $x$-events and a 1D BST of active $y$-coordinates | `02_01.png` |
| `03.mp4` | `03.txt` | **Kd-Trees (2D Orthogonal Range & Nearest Neighbor)**: Space-partitioning BST alternating vertical ($x$-coordinate) and horizontal ($y$-coordinate) splits; $O(R + \sqrt{N})$ worst-case ($O(R + \log N)$ typical) range search; $O(\log N)$ typical nearest-neighbor search with bounding-box pruning | `03_01a.png`, `03_01b.png`, `03_01c.png` |
| `04.mp4` | `04.txt` | **Interval Search Trees**: BST keyed on left endpoint `lo`, augmented at each node with the maximum right endpoint `max` in its subtree; $O(\lg N)$ any-intersection query | `04_01.png` |
| `05.mp4` | `05.txt` | **Orthogonal Rectangle Intersection**: Sweep-line + Interval Search Tree reducing 2D rectangle intersection (VLSI CAD design rule checking) from $O(N^2)$ to $O(N \log N + R \log N)$ | `05_01.png` |

---

### 1.3 Local Course Resources

- **Lecture Slides**:
  - `01_BalancedSearchTrees.pdf`
  - `02_GeometricSearch.pdf`
- **Interview Questions**:
  - `Interview Questions Balanced Search Trees (ungraded) Coursera.png` & `Interview Questions Balanced Search Trees (ungraded) Coursera(1).png` (Red-black BST with no extra memory for color bit, Document search minimum interval, Generalized queue using Red-Black BST keyed on integer index)

---

## 2. Programming Assignment: Kd-Trees

- **Assignment Directory**: [../../Assignments/w05/](../../Assignments/w05/) (symlinked via `Assignment`)
- **Official Spec & FAQ**: [README.md](../../Assignments/w05/README.md) | [FAQ_KD_Trees.md](../../Assignments/w05/FAQ_KD_Trees.md)
- **Starter Archive**: `init_kdtree.zip`

### 2.1 Problem Statement & Required APIs

Write a mutable data type representing a set of points in the unit square $[0, 1] \times [0, 1]$ supporting **2D orthogonal range search** (`range(RectHV rect)`) and **nearest-neighbor search** (`nearest(Point2D p)`) using two implementations with the identical public API:

1. **`PointSET`** (Brute-force implementation backed by `edu.princeton.cs.algs4.SET<Point2D>` — Red-Black BST):
   - `insert`, `contains` in $O(\log n)$ time; `range` and `nearest` in $\Theta(n)$ time.
2. **`KdTree`** (2d-tree spatial partitioning BST):
   - Alternating vertical (`VERT`, comparing $x$) and horizontal (`HOR`, comparing $y$) splitting lines.
   - **Range Search Pruning Rule**: Only explore a node and its subtrees if the query rectangle intersects the node's axis-aligned bounding box (`x.rect.intersects(rect)`).
   - **Nearest-Neighbor Pruning & Ordering Rule**:
     - Only explore a subtree if the distance squared from the query point `qp` to the subtree's bounding box (`x.rect.distanceSquaredTo(qp)`) is strictly less than the distance squared to the closest point discovered so far (`ncand.distanceSquaredTo(qp)`).
     - When choosing between two children, **always explore the subtree on the same side of the splitting line as the query point first**, maximizing the chance of tightening `ncand` to prune the second subtree.

---

## 3. Codebase & Dependency Mapping (Starter vs. `algs4.jar` vs. Your Implementation)

### 3.1 Provided in Starter `init_kdtree.zip`

| File / Directory | Purpose |
| :--- | :--- |
| `KdTreeVisualizer.java` | Interactive client that inserts points clicked by the user into `KdTree` and calls `kdtree.draw()`. |
| `RangeSearchVisualizer.java` | Interactive client comparing `PointSET.range(rect)` and `KdTree.range(rect)` on user-dragged rectangles. |
| `NearestNeighborVisualizer.java` | Interactive client highlighting the nearest neighbor to the mouse cursor for both `PointSET` (red) and `KdTree` (blue). |
| `KdTreeGenerator.java` | Generates $n$ uniform random points in $[0, 1]^2$. |
| `res/*.txt` | 24 point-set test files (`circle4.txt`–`circle10000.txt`, `input10.txt`–`input1M.txt`, `horizontal8.txt`, `vertical7.txt`, `kw1260.txt`). |

### 3.2 External Dependencies (`algs4.jar`)

| Imported Class | Used In | Exact Methods Called | Category for Rust Port |
| :--- | :--- | :--- | :--- |
| `Point2D` | `PointSET.java`, `KdTree.java`, Visualizers | `new Point2D(x, y)`, `x()`, `y()`, `distanceSquaredTo(Point2D)`, `equals(Object)`, `compareTo(Point2D)`, `draw()`, `drawTo()` | **Must implement in Rust** (`algs4_rs::geom2d::Point2D`) |
| `RectHV` | `PointSET.java`, `KdTree.java`, Visualizers | `new RectHV(xmin, ymin, xmax, ymax)`, `xmin()`, `ymin()`, `xmax()`, `ymax()`, `contains(Point2D)`, `intersects(RectHV)`, `distanceSquaredTo(Point2D)` | **Must implement in Rust** (`algs4_rs::geom2d::RectHV`) |
| `SET<Point2D>` | `PointSET.java` | `new SET<>()`, `add(p)`, `contains(p)`, `iterator()` | Replaced by `std::collections::BTreeSet<Point2D>` |
| `Queue<Point2D>` | `KdTree.java` | `new Queue<>()`, `enqueue(p)` | Replaced by `std::vec::Vec<Point2D>` |
| `In`, `StdDraw`, `StdOut`, `StdRandom` | Visualizers & `main()` | File loading & GUI | Replaced by `std::fs::read_to_string` |

### 3.3 Your Implemented Solution

1. **[PointSET.java](../../Assignments/w05/KDTree/src/PointSET.java)** (132 lines):
   - Wraps `SET<Point2D> set`, tracking `sz` and using `distanceSquaredTo` (avoiding `Math.sqrt` calls) in `nearest(Point2D p)`.
2. **[KdTree.java](../../Assignments/w05/KDTree/src/KdTree.java)** (360 lines):
   - **`Node` Structure**: `Point2D p`, `RectHV rect` (bounding box of the region represented by this node), `Node lb` (left/bottom child), `Node rt` (right/top child).
   - **Bounding-Box Construction (`getRectHV`)**: Computes a new node's `RectHV` only when a `null` link is reached during `insert()`, slicing the parent's `px.rect` along `px.p.x()` (if parent was `VERT`) or `px.p.y()` (if parent was `HOR`) based on `pcmp`.
   - **Duplicate Suppression**: Checks whether `p` matches `px.p` in both coordinates before allocating a new node (`if (pcmp == 0 && px != null)`), ensuring set semantics.
   - **Range Search (`inOrder`)**: Prunes subtrees where `!x.rect.intersects(rect)`, and enqueues `x.p` if `rect.contains(x.p)`.
   - **Nearest Neighbor (`nearest`)**:
     - Uses squared Euclidean distances everywhere (`cmpWithQP`, `cmpWithRect`).
     - Branches on `cmp <= 0` (comparing `qp.x()` vs `x.p.x()` for `VERT`, or `qp.y()` vs `x.p.y()` for `HOR`) to recurse into the query point's side first (`x.lb` if `cmp <= 0`, `x.rt` if `cmp > 0`).
     - Before recursing into the opposite child (`x.rt` or `x.lb`), calls `cmpWithRect(child, ncand, qp)` which compares `ncand.distanceSquaredTo(qp)` against `child.rect.distanceSquaredTo(qp)`; if `cmp <= 0`, prunes the opposite subtree!

---

## 4. Engineering Notes & Iteration Journey (from `notes.org`)

Your `notes.org` (14,341 lines) and git commits (`4304b84` $\rightarrow$ `d4259a0`) document the progression from **50% $\rightarrow$ 81% $\rightarrow$ 91% $\rightarrow$ 97% $\rightarrow$ 100%**:

- **Duplicate Point Handling in `insert` and `contains` (`50%` $\rightarrow$ `81%`)**:
  - Initially, points with an equal $x$-coordinate (on a `VERT` level) but different $y$-coordinate were either dropped as duplicates or sent down the wrong branch between `insert` and `contains`. Enforcing the tie-breaking convention (`cmp < 0` goes left/bottom `lb`; `cmp >= 0` goes right/top `rt`, while only returning early when *both* $x$ and $y$ match) resolved `contains` and `size` failures.
- **Pruning Rule Bug in `nearest()` (`81%` $\rightarrow$ `91%` $\rightarrow$ `97%`)**:
  - Two subtle bugs in `nearest()`:
    1. Using `cmp < 0` instead of `cmp <= 0` when deciding which subtree to visit first caused ties on the splitting line to search the wrong subtree first.
    2. Computing distance to the *parent's splitting line segment* (`horLineDiv`/`vertLineDiv`) instead of the **child's `RectHV` bounding box** (`x.rt.rect.distanceSquaredTo(qp)`).
- **Eliminating Unnecessary `Point2D[]` Allocations (`97%` $\rightarrow$ `100%`, commit `d4259a0`)**:
  - Removing leftover calls to `horLineDiv(x)` and `vertLineDiv(x)` inside the search path eliminated unnecessary `Point2D` allocations and passed every correctness, memory, and timing test (`35/35` correctness, `42/42` timing).

---

## 5. Rust (`std`) Re-Implementation Blueprint

1. **Shared `algs4_rs::geom2d` Module (`Point2D` and `RectHV`)**:
   - Implement `Point2D { pub x: f64, pub y: f64 }` with `Ord` (using `f64::total_cmp` on `y` then `x`, matching `Point2D.compareTo`) and `distance_squared_to(&self, other: &Point2D) -> f64`.
   - Implement `RectHV { pub xmin: f64, pub ymin: f64, pub xmax: f64, pub ymax: f64 }` with:
     - `contains(&self, p: &Point2D) -> bool`
     - `intersects(&self, that: &RectHV) -> bool`: `self.xmax >= that.xmin && self.ymax >= that.ymin && that.xmax >= self.xmin && that.ymax >= self.ymin`
     - `distance_squared_to(&self, p: &Point2D) -> f64`: clamping `dx` and `dy` to $0.0$ if inside $[xmin, xmax]$ / $[ymin, ymax]$, returning `dx * dx + dy * dy`.
2. **`KdTree` Memory Layout in Rust**:
   - You can use either `Option<Box<Node>>` (idiomatic recursive tree in safe Rust) or an arena `Vec<Node>` with `u32` child indices (which cuts pointer size from 64-bit to 32-bit and improves CPU cache locality during `nearest` traversal!).
   - Also note a minor edge case in `KdTree.java` line 78: `range()` returned `null` when `this.isEmpty()` instead of an empty `Queue<Point2D>`. In Rust, returning `Vec<Point2D>` (`Vec::new()` when empty) naturally avoids `Option` unwrapping for callers.
