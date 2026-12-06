# Week 3 (Part II): Maximum Flow / Minimum Cut, Radix Sorts & Baseball Elimination

- **Course**: [Algorithms, Part II](../../README.md) — Princeton University (Coursera)
- **Week**: 3 of 6 (Part II — Overall Week 9)
- **Topics**: Network Flow (`Ford-Fulkerson`, `Max-Flow Min-Cut Theorem`, `Edmonds-Karp Shortest Augmenting Path`, `Bipartite Matching`) & String Radix Sorts (`Key-Indexed Counting`, `LSD Radix Sort`, `MSD Radix Sort`, `3-Way String Quicksort`, `Suffix Arrays`)
- **Programming Assignment**: [Baseball Elimination](../../Assignments/w09/) (`Assign -> ../../Assignments/w09/`)
- **Final Score**: **100 / 100** (Correctness: `23/23`, Memory: `4/4`, Timing: `1/1` — see `Assign3_Baseball-2020-06-04.png`)

---

## 1. Course Curriculum & Lectures

- **Weekly Overview Capture**: `00_Overview.png`

### 1.1 Module 01 — Maximum Flow and Minimum Cut (`01- Maximum Flow and Minimum Cut/`)

Formulates two dual optimization problems on an edge-capacitated `FlowNetwork` with source $s$ and sink $t$: maximizing net flow from $s$ to $t$ (**Max-Flow**) and finding an $s$-$t$ cut $(A, B)$ of minimum crossing capacity (**Min-Cut**).

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Introduction to Max-Flow / Min-Cut**: Capacitated networks, $s$-$t$ cuts, net flow across a cut equals value of flow ($f(A, B) = |f|$), weak duality ($|f| \le \text{cap}(A, B)$) | `01_01a.png`, `01_02.png` |
| `02.mp4` | `02.txt` | **Ford-Fulkerson Algorithm**: **Residual Network** & **Augmenting Paths** (pushing bottleneck capacity $\Delta$ forward along non-full edges $c_e - f_e > 0$ and backward along non-empty edges $f_e > 0$) | `02_01a.png`, `02_01b.png` |
| `03.mp4` | `03.txt` | **Max-Flow Min-Cut Theorem**: Equivalent conditions: (i) there exists a cut with $\text{cap}(A, B) = |f|$; (ii) $f$ is a maxflow; (iii) there is no augmenting path in the residual network. Computing the min-cut $A$ as all vertices reachable from $s$ in the final residual network (`inCut(v)`)! | `03_01.png`, `03_02.png` |
| `04.mp4` | `04.txt` | **Running Time Analysis**: Integrality theorem; choosing augmenting paths: **Edmonds-Karp shortest augmenting path (BFS)** guarantees $\le \frac{1}{2} E V$ augmentations $\implies O(V E^2)$ worst-case time; Fattest path (Dijkstra) gives $O(E^2 \lg E \lg U)$ | `04_01.png` |
| `05.mp4` | `05.txt` | **Java Implementation**: `FlowEdge(v, w, capacity)` (`residualCapacityTo(vertex)`, `addResidualFlowTo(vertex, delta)`), `FlowNetwork`, and `FordFulkerson` (BFS queue finding shortest augmenting path, tracking `marked[v]` for `inCut(v)`) | `05_01.png` |
| `06.mp4` | `06.txt` | **Max-Flow Applications**: Maximum Bipartite Matching, Hall's Marriage Theorem via min-cut, **Baseball Elimination**, image segmentation | `06_01a.png`, `06_02.png`, `2020-06-02 Interview Questions Maximum Flow.png` |

---

### 1.2 Module 02 — Radix Sorts (`02 - Radix Sorts/`)

Breaks the $\Omega(N \lg N)$ comparison-sorting lower bound by exploiting the finite alphabet $R$ of string/integer keys.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Strings in Java**: `char` (16-bit UTF-16), immutability of `String`, $O(N)$ `substring()` copy in Java 7+ vs. $O(1)$ view in Java 6, alphabets (`R = 256` extended ASCII, `R = 65536` Unicode) | `01_01.png`, `01_02.png` |
| `02.mp4` | `02.txt` | **Key-Indexed Counting**: 4-step **stable** linear-time $\Theta(N + R)$ sort for small integer keys $0 \dots R-1$ using `count[R + 1]` offset accumulation (`count[a[i] + 1]++` $\rightarrow$ prefix sums $\rightarrow$ distribute `aux[count[a[i]]++] = a[i]`) | `02_01.png` |
| `03.mp4` | `03.txt` | **LSD (Least-Significant-Digit-First) String Sort**: Stable key-indexed counting from right to left ($d = W - 1 \dots 0$) on fixed-length strings of width $W$ in **$\Theta(W (N + R))$ time** | `03_01.png`, `03_02.png` |
| `04.mp4` | `04.txt` | **MSD (Most-Significant-Digit-First) String Sort**: Left-to-right recursive partitioning on $d$-th character (`charAt(s, d)` returning `-1` at end-of-string) for variable-length strings; `count[R + 2]` array allocation pitfall & Insertion Sort cutoff for small subarrays | `04_01.png` |
| `05.mp4` | `05.txt` | **3-Way String Quicksort (Sedgewick & Bentley)**: 3-way partitioning (`<`, `==`, `>`) on the $d$-th character! Avoids MSD's $O(R)$ array allocations, works in place, adapts to long common prefixes, and uses $\sim 2 N \ln N$ character compares on average *(used directly in Week 5's `CircularSuffixArray`!)* | `05_01.png` |
| `06.mp4` | `06.txt` | **Suffix Arrays**: Sorting all $N$ suffixes of a string for longest repeated substring (`LRS`) and keyword-in-context (`KWIC`) indexing; Manber-Myers $O(N \lg N)$ phase doubling | `06_01.png`, `06_02.png`, `2020-06-02 Interview Questions Radix Sorts.png` |

#### String Sorting Algorithms Comparison

| Algorithm | Stable? | In-Place? | Worst-Case Time | Average Time | Extra Space |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Mergesort** | Yes | No | $W N \lg N$ | $N \lg N$ | $N$ |
| **3-Way Quicksort (Objects)** | No | Yes | $W N^2$ | $W N \lg N$ | $\lg N$ |
| **LSD String Sort** | **Yes** | No | $2 W N$ | $2 W N$ | $N + R$ |
| **MSD String Sort** | **Yes** | No | $2 W N$ | $N \log_R N$ | $N + D R$ |
| **3-Way String Quicksort** | No | **Yes** | $1.39 W N \lg N$ | $1.39 N \lg N$ | $\lg N + W$ |

---

### 1.3 Local Course Resources

- **Lecture Slides**:
  - `64_MaxFlow.pdf`
  - `51_StringSorts.pdf`
- **Interview Questions**:
  - `2020-06-02 Interview Questions Maximum Flow.png` (Fattest path, Perfect matchings in $k$-regular bipartite graphs, Disjoint paths)
  - `2020-06-02 Interview Questions Radix Sorts.png` (2-Sum in linear time for 64-bit integers via LSD radix sort, American flag sort in-place key-indexed counting, Cyclic rotations)

---

## 2. Programming Assignment: Baseball Elimination

- **Assignment Directory**: [../../Assignments/w09/](../../Assignments/w09/) (symlinked via `Assignment`)
- **Official Spec & FAQ**: [README.md](../../Assignments/w09/README.md) | [FAQ_Baseball_Elimination.md](../../Assignments/w09/FAQ_Baseball_Elimination.md)
- **Starter Archive**: `baseball.zip`

### 2.1 Problem Statement & Max-Flow / Min-Cut Formulation

Given a division of $n$ teams where team $i$ has $w_i$ current wins, $l_i$ losses, $r_i$ remaining games, and $g_{ij}$ remaining games against team $j$, determine whether team $x$ is **mathematically eliminated** from finishing in first place (or tied for first), and if so, return a **certificate of elimination** subset $R \subseteq \text{Teams} \setminus \{x\}$ proving elimination because the average wins required by $R$ exceeds $w_x + r_x$:
$$\frac{\sum_{i \in R} w_i + \sum_{i, j \in R, i < j} g_{ij}}{|R|} > w_x + r_x$$

1. **Case 1 — Trivial Elimination**:
   - If $w_x + r_x < w_i$ for some team $i \ne x$, team $x$ cannot even catch team $i$'s current wins. Certificate of elimination: $R = \{i\}$.
2. **Case 2 — Non-Trivial Elimination (Max-Flow Reduction)**:
   - Construct a `FlowNetwork` with source $s = 0$, sink $t = V - 1$, $\binom{n-1}{2}$ **game vertices** $(i, j)$ for $i < j \ne x$, and $n - 1$ **team vertices** $i \ne x$:
     - Edge $s \to (i, j)$ with capacity $g_{ij}$ (total source capacity $G = \sum_{i < j \ne x} g_{ij}$).
     - Edges $(i, j) \to i$ and $(i, j) \to j$ with capacity $+\infty$.
     - Edge $i \to t$ with capacity $w_x + r_x - w_i \ge 0$.
   - Team $x$ is eliminated **iff** the max-flow value $|f^*| < G$.
   - Moreover, if eliminated, the set of team vertices $i$ on the source side of the minimum $s$-$t$ cut (`ff.inCut(v) == true`) forms a valid **certificate of elimination $R$**!

---

## 3. Codebase & Dependency Mapping (Starter vs. `algs4.jar` vs. Your Implementation)

### 3.1 Provided in Starter `baseball.zip`

- **Zero starter Java classes** — `BaseballElimination.java` and your custom test runners were written from scratch.
- **Test Datasets (`res/teams*.txt`)**: 55 division standings files (`teams1.txt`, `teams4.txt`, `teams4a.txt`, `teams5.txt`, `teams7.txt`, `teams8.txt`, `teams10.txt`, `teams12.txt`, `teams24.txt`, `teams29.txt`, `teams30.txt`, `teams32.txt`, `teams36.txt`, `teams42.txt`, `teams48.txt`, `teams50.txt`, `teams54.txt`, `teams60.txt`).

### 3.2 External Dependencies (`algs4.jar` & `java.util`)

| Imported Class | Used In | Exact Methods Called | Category for Rust Port |
| :--- | :--- | :--- | :--- |
| `FlowEdge` | `BaseballElimination.java` | `new FlowEdge(int v, int w, double capacity)` | **Must implement in Rust** (`algs4_rs::flow::FlowEdge`) |
| `FlowNetwork` | `BaseballElimination.java` | `new FlowNetwork(int V)`, `addEdge(FlowEdge e)` | **Must implement in Rust** (`algs4_rs::flow::FlowNetwork`) |
| `FordFulkerson` | `BaseballElimination.java` | `new FordFulkerson(FlowNetwork G, int s, int t)`, `value()`, `inCut(int v)` | **Must implement in Rust** (`algs4_rs::flow::FordFulkerson`) |
| `HashMap`, `HashSet`, `Arrays` | `BaseballElimination.java` | Name/ID maps & certificate set | Maps directly to `std::collections::{HashMap, HashSet}` and `Vec` |
| `In`, `StdOut`, `StdRandom` | `BaseballElimination.java`, `testTeams.java`, `testTImut.java` | File parsing & test output | Replaced by `std::fs::read_to_string` |

### 3.3 Your Implemented Solution

1. **[BaseballElimination.java](../../Assignments/w09/Baseball/src/BaseballElimination.java)** (306 lines):
   - **Data Structures**: Bidirectional team index maps (`teamNames: String -> Integer`, `teamIds: Integer -> String`), arrays `win[]`, `loss[]`, `rem[]`, matrix `gl[][]`, and `subset: HashMap<Integer, Set<Integer>>` caching the certificate of elimination for team `ix`.
   - **Compact Vertex Numbering (`genFlowNetwork`)**:
     - Allocates exactly $V = \frac{(n - 1)(n - 2)}{2} + n + 1$ vertices:
       - `0`: source $s$
       - `1 .. n - 1`: the $n - 1$ other teams (mapped cleanly via `mapnnid` and `mapidnn` skipping `ix`)
       - `n .. V - 2`: the $\binom{n-1}{2}$ remaining game pairs `(idT1, idT2)`
       - `V - 1`: sink $t$
     - Checks `!(Math.abs(ff.value() - t.last) < EPS)` (`EPS = 0.0001`), and if eliminated, extracts every team node `v` with `ff.inCut(v)` into `this.subset.get(ix)`.
2. **Custom Test Clients**:
   - `testTeams.java`: Standard division printer matching the specification example output.
   - `testTImut.java`: Randomized interleaved query tester verifying that calling `isEliminated(teamA)` and `certificateOfElimination(teamB)` in arbitrary orders does not corrupt cached `subset` state!

---

## 4. Engineering Notes & Iteration Journey (from `notes.org`)

Your `notes.org` (1,128 lines) shows how quickly this assignment converged (`95%` on Submission 1 $\rightarrow$ `97%` on Submission 3 $\rightarrow$ `100%` on Submission 4):

- **Interleaved Calls to `isEliminated` and `certificateOfElimination` (`95%` $\rightarrow$ `100%`)**:
  - Initially, calling `isEliminated(team1)` cleared or overwrote state before `certificateOfElimination(team2)` was called without a preceding `isEliminated(team2)`. Writing `testTImut.java` reproduced the exact sequence and verified the fix (`if (!this.subset.containsKey(ix)) isEliminated(team);`), achieving **23/23 correctness (100%)**.

---

## 5. Rust (`std`) Re-Implementation Blueprint

1. **Shared `algs4_rs::flow` Module (`FlowEdge`, `FlowNetwork`, `FordFulkerson`)**:
   - Because each `FlowEdge` is shared between the adjacency list of `v` (forward edge) and `w` (backward edge) and its `flow` field is mutated during augmentation, in Rust **do NOT use `Rc<RefCell<FlowEdge>>`**!
   - Instead, store all edges in a flat `edges: Vec<FlowEdge>` inside `FlowNetwork`, and have `adj: Vec<Vec<usize>>` store **edge indices** (`usize`) into `self.edges`!
   - Then `FordFulkerson` (Edmonds-Karp BFS) stores `edge_to: Vec<Option<usize>>` (storing the edge index that reached vertex $v$) and mutates `network.edges[edge_idx].add_residual_flow_to(v, bottle)` with zero `Rc`/`RefCell` overhead and 100% safe Rust!
2. **Integer Capacities in Rust**:
   - In Baseball Elimination, all game counts and win differences are non-negative integers (`u32` / `i64`, with `i64::MAX` for $\infty$ capacity). Using `i64` capacities in `FlowNetwork` (or generic/f64) avoids floating-point `EPS` comparisons altogether!
