# Week 3: Mergesort, Quicksort & Collinear Points

- **Course**: [Algorithms, Part I](../../README.md) — Princeton University (Coursera)
- **Week**: 3 of 6 (Part I)
- **Topics**: Divide-and-Conquer Sorting (`Mergesort`, `Bottom-Up Mergesort`, `Sorting Complexity Lower Bound`, `Comparators`, `Stability`, `Quicksort`, `Quickselect`, `3-Way Partitioning`)
- **Programming Assignment**: [Collinear Points](../../Assignments/w03/) (`Assign -> ../../Algo_Assign/w3`)
- **Final Score**: **100 / 100** (Correctness: `41/41`, Memory: `1/1`, Timing: `41/41`)

---

## 1. Course Curriculum & Lectures

### 1.1 Module 01 — Mergesort (`01- Mergesort/`)

Covers recursive top-down and non-recursive bottom-up Mergesort, the information-theoretic $\Omega(N \lg N)$ comparison sorting lower bound, Java's `Comparator` interface, and sorting stability.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Top-Down Mergesort**: Abstract in-place merge with auxiliary array `aux[]`, recurrence $C(N) \le 2 C(N/2) + N \implies \le N \lg N$ compares; practical optimizations (Insertion Sort cutoff for $N \le 7$, early stop if `a[mid] <= a[mid+1]`, eliminating `aux` copy by alternating roles in recursion) | `01_01.png` |
| `02.mp4` | `02.txt` | **Bottom-Up Mergesort**: Non-recursive pass over subarrays of size $sz = 1, 2, 4, 8, \dots$ in $\Theta(N \lg N)$ time | `02_01.png` |
| `03.mp4` | `03.txt` | **Sorting Complexity**: Decision tree model ($N!$ leaves $\implies \text{height} \ge \lg(N!) \sim N \lg N$ by Stirling's approximation); Mergesort is asymptotically optimal in compares but not space ($\Theta(N)$ auxiliary space) | `03_01.png` |
| `04.mp4` | `04.txt` | **Comparators**: Decoupling natural order (`Comparable<T>`) from alternate orderings (`Comparator<T>`); polar-order comparator in Graham scan | `04_01.png` |
| `05.mp4` | `05.txt` | **Stability**: Preserving relative order of items with equal keys; why Insertion Sort and Mergesort are **stable** (never move equal keys past each other), while Selection Sort, Shellsort, and standard Quicksort are **unstable** | `05_01a.png`, `05_01b.png`, `TODO_Interview_Questions_Mergesort.png` |

---

### 1.2 Module 02 — Quicksort (`02 - Quicksort/`)

Covers Tony Hoare's in-place partitioning algorithm, randomized performance guarantees, linear-time order statistics (Quickselect), Dijkstra's 3-way partitioning for duplicate keys, and engineering system sorts.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Quicksort**: Random shuffle for probabilistic guarantee, 2-way Hoare partitioning (`i` scanning right, `j` scanning left, stop on equal keys!), $\sim 1.39 N \lg N$ average compares vs. $\sim \frac{1}{2} N^2$ worst case; median-of-3 pivot & Insertion Sort cutoff | `01_01.png` |
| `02.mp4` | `02.txt` | **Selection (Quickselect)**: Finding the $k$-th smallest item in **linear** $\Theta(N)$ average time ($N + N/2 + N/4 + \dots \approx 2N$ compares) by recursing into only one partition | `02_01.png` |
| `03.mp4` | `03.txt` | **Duplicate Keys (Dijkstra's 3-Way Partitioning)**: Partitioning into `< v`, `== v`, `> v` using pointers `lt`, `i`, `gt`; entropy-optimal $O(N \H)$ time (reduces from $\Theta(N \lg N)$ to $\Theta(N)$ when only a constant number of distinct keys exist) | `03_01.png` |
| `04.mp4` | `04.txt` | **System Sorts**: Bentley-McIlroy 3-way partitioning (Tukey's ninther), why Java uses dual-pivot Quicksort for primitives and Timsort/Mergesort for objects (stability + cheap reference movement) | `04_01a.png`, `04_01b.png`, `TODO_Interview_Questions_Quicksort.png` |

#### Sorting Algorithms Summary Table

| Algorithm | In-Place? | Stable? | Best | Average | Worst | Remarks |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Selection Sort** | Yes | No | $\frac{1}{2} N^2$ | $\frac{1}{2} N^2$ | $\frac{1}{2} N^2$ | $N$ exchanges always |
| **Insertion Sort** | Yes | **Yes** | $N$ | $\frac{1}{4} N^2$ | $\frac{1}{2} N^2$ | Fast for small $N$ or partially sorted inputs |
| **Shellsort** | Yes | No | $N \lg N$ | $?$ | $O(N^{3/2})$ | Tight code footprint, sub-quadratic |
| **Mergesort** | No ($\Theta(N)$ aux) | **Yes** | $\frac{1}{2} N \lg N$ | $N \lg N$ | $N \lg N$ | Optimal compare bound; stable |
| **Quicksort (2-way)** | Yes ($O(\lg N)$ stack) | No | $N \lg N$ | $2 N \ln N$ | $\frac{1}{2} N^2$ | Fastest in practice; shuffle avoids $O(N^2)$ |
| **3-Way Quicksort** | Yes ($O(\lg N)$ stack) | No | $N$ | $2 N \ln N$ | $\frac{1}{2} N^2$ | Entropy-optimal on duplicate keys |

---

### 1.3 Local Course Resources

- **Lecture Slides**:
  - `w3_Mergesort.pdf`
  - `w3_Quicksort.pdf`
- **Supplementary Course Notes (`../Resources/`)**:
  - `cm06-sorting-interview-post.pdf` — Precept notes on Sorting & Interview Problems
  - `cm07-interview-contd.pdf` — Continuation of sorting/collinear points analysis
- **Interview Questions**:
  - `01- Mergesort/TODO_Interview_Questions_Mergesort.png` (Merging with smaller auxiliary array, Counting inversions, Shuffling a linked list)
  - `02 - Quicksort/TODO_Interview_Questions_Quicksort.png` (Nuts and bolts, Selection in two sorted arrays, Decimal dominants)

---

## 2. Programming Assignment: Collinear Points

- **Assignment Directory**: [../../Assignments/w03/](../../Assignments/w03/) (symlinked via `Assignment`)
- **Official Spec & FAQ**: [README.md](../../Assignments/w03/README.md) | [FAQ_Collinear_Points.md](../../Assignments/w03/FAQ_Collinear_Points.md)
- **Starter Archive**: `init_collinear.zip`

### 2.1 Problem Statement & Required APIs

Given a set of $n$ distinct points in the plane, find every **maximal line segment** that connects a subset of **4 or more** of the points:

1. **`Point`** (Immutable 2D integer point $(x, y)$ with $0 \le x, y \le 32,767$):
   - `compareTo(Point that)`: natural order by $y$-coordinate, breaking ties by $x$-coordinate.
   - `slopeTo(Point that)`: $(y_1 - y_0) / (x_1 - x_0)$, returning `+0.0` for horizontal segments, `Double.POSITIVE_INFINITY` for vertical segments, and `Double.NEGATIVE_INFINITY` for degenerate segments (`this == that`).
   - `slopeOrder()`: returns a `Comparator<Point>` comparing two points by the slopes they make with the invoking point.
2. **`BruteCollinearPoints`**:
   - Examines 4 points at a time in $\Theta(n^4)$ time and $\Theta(n)$ space (assuming no 5 or more points are collinear).
3. **`FastCollinearPoints`**:
   - For each origin point $p$, sorts the other points according to the slopes they make with $p$; any 3 (or more) adjacent points with equal slope to $p$ are collinear with $p$.
   - Must run in **$O(n^2 \log n)$ time** and **$\Theta(n)$ space**, returning **only maximal segments** (no subsegments or duplicates even when 5, 6, or more points are collinear).

---

## 3. Codebase & Dependency Mapping (Starter vs. `algs4.jar` vs. Your Implementation)

### 3.1 Provided in Starter `init_collinear.zip`

| File / Directory | Purpose |
| :--- | :--- |
| [LineSegment.java](../../Assignments/w03/Colinear/src/LineSegment.java) | **Complete immutable class** (`LineSegment(Point p, Point q)`, `draw()`, `toString()`). Intentionally hides endpoint getters (`p` and `q` are `private`) so clients cannot inspect `LineSegment` after construction! |
| [Point.java](../../Assignments/w03/Colinear/src/Point.java) | **Skeleton provided** (`x`, `y`, constructor, `draw()`, `drawTo()`, `toString()`); you implemented `slopeTo`, `compareTo`, `slopeOrder`, and `main`. |
| `res/*.txt` | 43 test point sets (`input6.txt`, `input8.txt`, `input9.txt`, `input40.txt`, `input400.txt`, `kw1260.txt`, `rs1423.txt`, `equidistant.txt`, `grid4x4.txt`, `horizontal100.txt`, `vertical100.txt`, `mystery10089.txt`). |

### 3.2 External Dependencies (`algs4.jar` & `java.util`)

| Imported Class | Used In | Exact Methods Called | Category for Rust Port |
| :--- | :--- | :--- | :--- |
| `java.util.Arrays`, `Collections`, `ArrayList`, `Comparator` | `Point.java`, `BruteCollinearPoints.java`, `FastCollinearPoints.java` | `Arrays.sort`, `Arrays.copyOf`, `Collections.sort`, `ArrayList`, `Comparator` | Maps directly to Rust `std::cmp::Ordering`, `slice::sort_by`, `Vec` |
| `StdDraw` | `Point.java`, `LineSegment.java`, `Test*` | `point()`, `line()`, `show()` | GUI only; not required for core algorithm or tests |
| `In`, `StdOut` | `TestBruteColinearPoints.java`, `TestFastColinearPoints.java` | File parsing & printing | Replaced by `std::fs::read_to_string` |

*Key Insight for Rust*: **`BruteCollinearPoints` and `FastCollinearPoints` have ZERO algorithmic dependencies on `algs4.jar`!** They use only standard array sorting and `Vec`/`ArrayList`.

### 3.3 Your Implemented Solution

1. **[Point.java](../../Assignments/w03/Colinear/src/Point.java)** (183 lines):
   - Handles all IEEE-754 floating-point edge cases (`+0.0`, `Double.NEGATIVE_INFINITY`, `Double.POSITIVE_INFINITY`) and uses `Double.compare(slope1, slope2)` inside the inner `SlopeOrder` comparator.
   - Includes a thorough `main()` assertion suite verifying natural order, horizontal/vertical/degenerate slopes, and `slopeOrder()`.
2. **[BruteCollinearPoints.java](../../Assignments/w03/Colinear/src/BruteCollinearPoints.java)** (86 lines):
   - Validates input array (rejecting `null` array, `null` elements, and duplicates while sorting `this.points` incrementally).
   - 4-nested loop enforcing canonical order $p_0 < p_1 < p_2 < p_3$ (`p1.compareTo(p0) <= 0` continue, etc.) and checking `Double.compare(slopeP0P1, slopeP0P2) == 0 && Double.compare(slopeP0P1, slopeP0P3) == 0`.
   - Returns defensive copy `Arrays.copyOf(this.lSeg, this.numSeg)` from `segments()`.
3. **[FastCollinearPoints.java](../../Assignments/w03/Colinear/src/FastCollinearPoints.java)** (161 lines):
   - **Only-Forward Candidate Copy (`aryCpy`)**: For each origin `p0` in the naturally sorted `points` array, copies only points strictly greater than `p0` (`sz` shrinks by 1 each iteration, breaking early when `sz < 4`) and sorts them by `p0.slopeOrder()`.
   - **Subsegment Deduplication via `Triple` (`<orig, dest, slope>`)**:
     - Because `LineSegment` does not expose its `p` and `q` endpoints, when 5+ points $p_0 < p_1 < p_2 < p_3 < p_4$ are collinear, scanning from $p_0$ produces `(p0, p4, s)` and scanning from $p_1$ produces the subsegment `(p1, p4, s)`.
     - Your solution records every detected run of length $\ge 3$ as a `Triple(orig, dest, slope)` (where `dest` is the maximal endpoint because `points` was pre-sorted in natural order and `Arrays.sort` on objects is a **stable** Timsort!).
     - After scanning all origins, sorts `ArrayList<Triple> lpt` using `DestSlopeOrder` (by `dest`, breaking ties by `slope`), and filters out any subsegment where `orig` is larger than an earlier triple sharing the same `(dest, slope)`.
4. **Custom Test Harnesses & Experimental Backups**:
   - `TestBruteColinearPoints.java` & `TestFastColinearPoints.java`: CLI runners that load `res/*.txt`, print segments, and plot them.
   - `FastCollinearPointsTooSlow.java.BAK`, `CartPt2D.java.OFF.BAK`, `LineSeg.java.OFF.BAK`: Earlier prototypes explored during subsegment deduplication debugging.

---

## 4. Engineering Notes & Iteration Journey (from `notes.org`)

Your `notes.org` (15,460 lines) tracks the progression from **48% $\rightarrow$ 70% $\rightarrow$ 90% $\rightarrow$ 92% $\rightarrow$ 88% $\rightarrow$ 100%**:

- **Null & Duplicate Validation + Defensive Immutability (`48%` $\rightarrow$ `70%`)**:
  - The autograder mutates the caller's `Point[]` array after calling the constructor and mutates the `LineSegment[]` array returned by `segments()`. Cloning `this.points` in the constructor and returning `Arrays.copyOf(this.lSeg, this.numSeg)` in `segments()` passed the immutability checks (`Test 10`).
- **The Subsegment Problem on 5+ Collinear Points (`70%` $\rightarrow$ `92%` $\rightarrow$ `100%`)**:
  - Initially, checking if a new segment was a subsegment of an already-discovered segment using an $O(S)$ scan over discovered segments caused timing tests on dense grids (`grid4x4.txt`, `kw1260.txt`, `rs1423.txt`) to degrade to quadratic/cubic in the number of segments (`FastCollinearPointsTooSlow.java.BAK`).
  - Replacing the linear scan with the `Triple(orig, dest, slope)` collection + a single $O(S \log S)$ sort by `(dest, slope)` reduced deduplication to a single linear pass, achieving **41/41 correctness and 41/41 timing (100%)**.

---

## 5. Rust (`std`) Re-Implementation Blueprint

1. **Zero External Dependencies**:
   - Everything needed is in Rust's `std`: `Point(i32, i32)` implements `Ord`, `PartialOrd`, `Eq`, `PartialEq`, `Copy`, `Clone`.
   - Use `f64::total_cmp(&slope1, &slope2)` (stabilized in Rust `std`) instead of `PartialOrd` to compare `f64` slopes cleanly (handles `-INF`, `+0.0`, `+INF` with a total order!).
2. **Even Cleaner Subsegment Elimination in Rust (Zero Extra Allocation)**:
   - In Rust, `slice::sort_by` is a **stable** merge sort (drift sort / pattern-defeating merge sort).
   - You can either port your `Triple` deduplication directly OR use the **canonical origin check**:
     - For each point `p0` in the naturally sorted `points` slice, copy all $n - 1$ other points into a single reusable buffer `aux` (naturally sorted) and call `aux.sort_by(|a, b| p0.slope_order(a, b))`.
     - Because `sort_by` is **stable**, any contiguous run `aux[start..end]` of $\ge 3$ points with equal slope to `p0` remains sorted in natural order (`aux[start] < aux[start + 1] < ... < aux[end - 1]`).
     - Therefore, `p0` is the **minimal endpoint of the maximal collinear segment if and only if `p0 < aux[start]`**! If `p0 > aux[start]`, `aux[start]` is smaller than `p0`, meaning this exact line was already emitted when `aux[start]` was the origin—so you simply skip it in $O(1)$ time with zero `Triple` storage!
