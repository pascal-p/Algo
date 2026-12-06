# Week 6 (Part II): Reductions, Linear Programming & Intractability

- **Course**: [Algorithms, Part II](../../README.md) — Princeton University (Coursera)
- **Week**: 6 of 6 (Part II Finale — Overall Week 12)
- **Topics**: Computational Complexity & Problem-Solving Models (`Polynomial-Time Reductions`, `Lower Bounds`, `Linear Programming`, `Dantzig's Simplex Algorithm`, `LP Duality & Max-Flow/Shortest-Path Reductions`, `$P$ vs. $NP$`, `Cook-Levin Theorem & 3-SAT`, `Karp's 21 $NP$-Complete Problems`, `Coping with Intractability`)
- **Programming Assignment**: *None* (Course Part II theoretical capstone; see local summary `overview.org`)

---

## 1. Course Curriculum & Lectures

- **Local Lecture Overview**: `overview.org`

### 1.1 Module 01 — Reductions (`01- Reductions/`)

Formalizes the technique used throughout the course: solving a new problem $X$ by transforming it into an instance of a known problem $Y$ ($X \le_P Y$).

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Introduction to Reductions**: Definition of linear/polynomial-time reduction $X \le_P Y$: (1) design algorithms for $X$ using an oracle for $Y$, (2) establish lower bounds for $Y$ from known lower bounds on $X$, (3) classify problem difficulty | `01_01.png` |
| `02.mp4` | `02.txt` | **Designing Algorithms via Reduction**: Convex Hull $\equiv$ Sorting; Undirected Shortest Paths $\le_P$ Directed Shortest Paths; Bipartite Matching $\le_P$ Max-Flow; Baseball Elimination $\le_P$ Max-Flow | `02_01.png` |
| `03.mp4` | `03.txt` | **Establishing Lower Bounds**: $\text{Sorting} \le_L \text{Convex Hull}$ (via parabola $y = x^2$ lift) proves $\Omega(N \lg N)$ lower bound on Convex Hull; $\text{3-Sum} \le_L \text{3-Collinear}$ proves conditional $\Omega(N^2)$ barrier | `03_01.png` |
| `04.mp4` | `04.txt` | **Classifying Problems**: Equivalence classes of problems under reduction (Sorting $\equiv$ Convex Hull; Matrix Multiplication $\equiv$ Matrix Inversion; Integer Multiplication $\equiv$ Division) | `04_01.png`, `2020-06-17 Interview Questions Reductions.png` |

---

### 1.2 Module 02 — Linear Programming (`02 - Linear Programming /`)

Studies the ultimate continuous optimization problem-solving model—maximizing a linear objective function subject to linear inequalities—and George Dantzig's **Simplex Algorithm**.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Brewer's Problem**: Toy 2-variable linear program (ale vs. beer subject to corn, hops, and malt constraints); geometric interpretation: feasible region is a **convex polyhedron**, optimum always occurs at an **extreme point (vertex)** | `01_01.png`, `01_02.png` |
| `02.mp4` | `02.txt` | **Simplex Algorithm (Dantzig, 1947)**: Walk along edges of the convex polytope from vertex to adjacent vertex of higher objective value until local (= global, by convexity!) optimum is reached | `02_01.png` |
| `03.mp4` | `03.txt` | **Simplex Implementation (Tableau & Pivoting)**: Standard form via **slack variables** ($A x + s = b, x \ge 0, s \ge 0$); **Bland's Rule** (choose lowest-indexed entering column with positive objective coefficient and lowest-indexed leaving row via minimum-ratio test) prevents cycling; Gauss-Jordan pivot step | `03_01.png`, `03_02.png` |
| `04.mp4` | `04.txt` | **Linear Programming Reductions**: Modeling **Max-Flow** and **Shortest Paths** as Linear Programs; LP Duality (Max-Flow Min-Cut Theorem is a special case of Strong LP Duality!); Ellipsoid (Khachiyan) & Interior-Point (Karmarkar) polynomial-time LP algorithms vs. Integer Linear Programming (**ILP**, which is $NP$-hard!) | `04_01.png`, `2020-06-17 Interview Questions Linear Programming.png` |

---

### 1.3 Module 03 — Intractability (`03 - Intractability/`)

Closes the course with computational complexity theory: $P$, $NP$, $NP$-completeness, polynomial reductions from `3-SAT`, and practical strategies for tackling $NP$-hard problems.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Introduction to Intractability**: Turing machines, Church-Turing thesis, halting problem (undecidability) vs. polynomial-time tractability | `01_01.png` |
| `02.mp4` | `02.txt` | **Search Problems**: `LSL` (Linear Systems), `LP` (Linear Programming), `ILP` (0-1 Integer Linear Programming), `SAT` (Boolean Satisfiability), `FACT` (Integer Factoring) | `02_01a.png`, `02_01b.png` |
| `03.mp4` | `03.txt` | **The Classes $P$ and $NP$**: **$NP$** = search/decision problems whose solutions can be **verified (certified)** in polynomial time (equivalently, solved in polynomial time on a **Nondeterministic** Turing Machine); **$P$** = problems solvable in polynomial time on a deterministic Turing machine; the $P = NP$ Clay Millennium Prize question | `03_01.png`, `03_02.png` |
| `04.mp4` | `04.txt` | **Classifying Problems (Poly-Time Reductions from `3-SAT`)**: Reducing $\text{3-SAT} \le_P \text{3-COLOR}$, $\text{3-SAT} \le_P \text{IND-SET}$ (Independent Set), $\text{IND-SET} \equiv \text{VERTEX-COVER} \equiv \text{CLIQUE}$, $\text{3-SAT} \le_P \text{ILP}$ | `04_01.png` |
| `05.mp4` | `05.txt` | **$NP$-Completeness**: A problem $Y \in NP$ is **$NP$-complete** if $X \le_P Y$ for every $X \in NP$; **Cook-Levin Theorem** (`SAT` is $NP$-complete); Richard Karp's 21 $NP$-complete problems (Hamilton Cycle, TSP, Subset-Sum, Knapsack, Graph 3-Coloring); why tiny specification changes flip $P \leftrightarrow NP$-complete (`Euler Tour` vs. `Hamilton Cycle`; `Shortest Path` vs. `Longest Simple Path`; `2-SAT` vs. `3-SAT`; `LP` vs. `ILP`; `Min-Cut` vs. `Max-Cut`) | `05_01.png` |
| `06.mp4` | `06.txt` | **Coping with Intractability**: Exploiting intractability for cryptography (RSA & Factoring); special cases (trees/DAGs); heuristics & local search (2-opt / Simulated Annealing for TSP); approximation algorithms with provable bounds; exponential search with pruning (branch-and-bound, DPLL/CDCL SAT solvers) | `06_01.png`, `2020-06-17 Interview Questions Intractability.png` |

---

### 1.4 Local Course Resources

- **Lecture Slides**:
  - `65_Reductions.pdf`
  - `99_LinearProgramming.pdf`
  - `66_Intractability.pdf`
- **Supplementary Course Notes (`../../Algorithms - Part 1/Resources/`)**:
  - `cm18-DynamicProgramming.pdf` — Precept notes on Dynamic Programming (Bellman-Ford, Seam Carving, Knapsack)
  - `cm20-LinearProgramming.pdf` — Precept notes on Linear Programming & Reductions
  - `cm22-testReview2.pdf` — Part II Final Exam Review
- **Interview Questions**:
  - `2020-06-17 Interview Questions Reductions.png` (Longest palindromic substring via Suffix Array + LCP, 3-Sum quadratic reductions)
  - `2020-06-17 Interview Questions Linear Programming.png` (Zero-sum two-person games / Minimax theorem via LP duality)
  - `2020-06-17 Interview Questions Intractability.png` (Search-to-decision self-reducibility for SAT and 3-Coloring)

---

## 2. Bridge to Stanford Algorithms Specialization (`../../Stanford_Algos/`)

Week 6 of Princeton Part II directly sets the stage for **Course 3 & Course 4 of Stanford's Algorithms Specialization** (`../../Stanford_Algos/C03` and `C04`), where you implemented Dynamic Programming, Knapsack, All-Pairs Shortest Paths (Floyd-Warshall / Johnson's algorithm), NP-Complete TSP heuristics/DP, and 2-SAT (Papadimitriou's randomized local search / SCC) in **Julia**!
