# Week 1 (Part II): Undirected Graphs, Directed Graphs & WordNet

- **Course**: [Algorithms, Part II](../../README.md) — Princeton University (Coursera)
- **Week**: 1 of 6 (Part II — Overall Week 7)
- **Topics**: Graph Theory & Traversals (`Undirected Graphs`, `Depth-First Search`, `Breadth-First Search`, `Connected Components`, `Bipartite / Cycle Detection`, `Directed Graphs`, `Topological Sort`, `Kosaraju-Sharir Strongly Connected Components`)
- **Programming Assignment**: [WordNet](../../Assignments/w07/) (`Assign -> ../../Assignments/w07/`)
- **Final Score**: **100 / 100** (Correctness: `36/36`, Memory: `4/4`, Timing: `27/27` — see `Assign1_WordNet_2020-05-26.png`)

---

## 1. Course Curriculum & Lectures

### 1.1 Module 01 — Course Introduction (`01 - Intro/`)

- **Slide Deck**: `00_Intro.pdf`
- **Notes**: `notes.org` — Transition from Part I (fundamental data structures, sorting, and searching) to Part II (graph algorithms, string algorithms, and combinatorial optimization/intractability).

---

### 1.2 Module 02 — Undirected Graphs (`02 - Undirected Graphs/`)

Introduces the graph data type (`Graph`), representations (adjacency matrix vs. adjacency lists), DFS, BFS, and connected components.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Introduction to Graphs**: Terminology (path, cycle, Euler tour, Hamilton tour, connectivity, biconnectivity, planarity, graph isomorphism) | `01_01.png` |
| `02.mp4` | `02.txt` | **Graph API & Representations**: Adjacency-lists representation (`Bag<Integer>[] adj`) uses $\Theta(V + E)$ space and $\Theta(1)$ edge addition, outperforming $\Theta(V^2)$ adjacency matrices on sparse real-world graphs; decoupling `Graph` data type from graph-processing clients | `02_01.png` |
| `03.mp4` | `03.txt` | **Depth-First Search (DFS)**: Trémaux maze exploration; recursive marking `marked[v]` and parent-link tree `edgeTo[w] = v` in $\Theta(V + E)$ time | `03_01.png` |
| `04.mp4` | `04.txt` | **Breadth-First Search (BFS)**: FIFO `Queue` traversal visiting vertices in increasing distance (`distTo[v]`) from source $s$; computes **shortest paths** (fewest edges) in $\Theta(V + E)$ time; Kevin Bacon / Erdős numbers | `04_01.png` |
| `05.mp4` | `05.txt` | **Connected Components (`CC`)**: Preprocessing a static graph in $\Theta(V + E)$ time via DFS to assign `id[v]` component identifiers for $O(1)$ `connected(v, w)` queries (vs. Union-Find for dynamic edge streams) | `05_01.png` |
| `06.mp4` | `06.txt` | **Graph Challenges**: Cycle detection via DFS, Two-colorability (Bipartite graph check via DFS), Seven Bridges of Königsberg (Eulerian tour iff connected and all vertices have even degree) | `06_01.png`, `Interview Questions - Undirected Graphs.png` |

---

### 1.3 Module 03 — Directed Graphs (`03 - Directed Graphs/`)

Extends graph traversal to directed graphs (`Digraph`), directed acyclic graphs (DAGs), topological sorting, and strong connectivity.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Introduction to Digraphs**: Indegree, outdegree, directed paths/cycles; applications (road networks, food webs, control-flow graphs, dependency resolution, WordNet) | `01_01.png` |
| `02.mp4` | `02.txt` | **Digraph API**: `Digraph(int V)`, `addEdge(v, w)`, `adj(v)`, `reverse()` | `02_01.png` |
| `03.mp4` | `03.txt` | **Digraph Search**: Reachability via Directed DFS (mark-and-sweep garbage collection, program control-flow analysis) & **Multi-Source Shortest Paths via Directed BFS** (web crawler) | `03_01.png` |
| `04.mp4` | `04.txt` | **Topological Sort**: Directed cycle detection (`DirectedCycle` using `onStack[]` recursion stack); **Depth-First Orders** (`DepthFirstOrder`): **reverse postorder** of a DAG is a valid topological sort! | `04_01.png` |
| `05.mp4` | `05.txt` | **Strong Components (Kosaraju-Sharir Algorithm)**: Mutual reachability equivalence classes ($v \leftrightarrow w$); kernel DAG of strong components; two-pass $\Theta(V + E)$ algorithm: (1) compute reverse postorder of $G^R$, (2) run DFS on $G$ visiting vertices in that order | `05_01.png`, `05_02.png`, `Interview Questions - Directed Graphs.png` |

---

### 1.4 Local Course Resources

- **Lecture Slides & Notes**:
  - `00_Intro.pdf`
  - `41_Undirected_Graphs.pdf` & `02 - Undirected Graphs/notes.org`
  - `42_Directed_Graphs.pdf`
- **Interview Questions**:
  - `Interview Questions - Undirected Graphs.png` (Nonrecursive DFS, Diameter and center of a tree, Euler cycle)
  - `Interview Questions - Directed Graphs.png` (Shortest directed cycle, Hamiltonian path in a DAG, Reachable vertex in a DAG / Digraph)

---

## 2. Programming Assignment: WordNet

- **Assignment Directory**: [../../Assignments/w07/](../../Assignments/w07/) (symlinked via `Assignment`)
- **Official Spec & FAQ**: [README.md](../../Assignments/w07/README.md) | [FAQ_WordNet.md](../../Assignments/w07/FAQ_WordNet.md)
- **Starter Archive**: `wordnet.zip`

### 2.1 Problem Statement & Required APIs

WordNet is a semantic lexicon for the English language that groups synonymous nouns into **synsets** (vertices) and connects hyponyms (more specific synsets) to hypernyms (more general synsets) via directed edges $v \to w$, forming a **rooted DAG** ($82,192$ vertices and $84,505$ edges in the full dataset):

1. **`SAP` (Shortest Ancestral Path)** — Immutable data type taking a general `Digraph G` (not necessarily a DAG!):
   - An **ancestral path** between $v$ and $w$ is a directed path from $v$ to a common ancestor $x$, together with a directed path from $w$ to the same ancestor $x$.
   - `length(int v, int w)` / `ancestor(int v, int w)`: length and common ancestor $x$ minimizing $\text{dist}(v, x) + \text{dist}(w, x)$ (or `-1` if no common ancestor exists).
   - `length(Iterable<Integer> v, Iterable<Integer> w)` / `ancestor(Iterable<Integer> v, Iterable<Integer> w)`: shortest ancestral path between **any** vertex in subset $v$ and **any** vertex in subset $w$ via multi-source BFS.
2. **`WordNet`** — Immutable data type built from `synsets.txt` and `hypernyms.txt`:
   - Must validate that the input forms a **rooted DAG** (acyclic and contains **exactly one root** vertex with outdegree 0), throwing `IllegalArgumentException` otherwise.
   - `nouns()`, `isNoun(String word)`, `distance(String nounA, String nounB)`, `sap(String nounA, String nounB)`.
3. **`Outcast`** — Semantic relatedness client:
   - Given an array of nouns $x_1 \dots x_n$, identifies the least related noun $\arg\max_{x_i} \sum_{j=1}^n \text{distance}(x_i, x_j)$.

---

## 3. Codebase & Dependency Mapping (Starter vs. `algs4.jar` vs. Your Implementation)

### 3.1 Provided in Starter `wordnet.zip`

- **Zero starter Java classes** — `WordNet.java`, `SAP.java`, and `Outcast.java` were written from scratch.
- **Test Datasets (`res/*.txt`)**: 99 files in `../../Assignments/w07/WordNet/res/` including the full `synsets.txt` / `hypernyms.txt`, invalid cycle/multi-root graphs (`hypernyms3InvalidCycle.txt`, `hypernyms3InvalidTwoRoots.txt`, `hypernyms6InvalidCycle+Path.txt`), SAP test digraphs (`digraph1.txt`–`digraph9.txt`, `digraph-wordnet.txt`, `digraph-ambiguous-ancestor.txt`), and outcast queries (`outcast5.txt`, `outcast8.txt`, `outcast11.txt`).

### 3.2 External Dependencies (`algs4.jar` & `java.util`)

| Imported Class | Used In | Exact Methods Called | Category for Rust Port |
| :--- | :--- | :--- | :--- |
| `Digraph` | `WordNet.java`, `SAP.java` | `new Digraph(int V)`, `new Digraph(Digraph G)` (deep copy!), `V()`, `addEdge(int v, int w)`, `adj(int v)` | **Must implement in Rust** (`algs4_rs::digraph::Digraph`) |
| `DirectedCycle` | `WordNet.java` | `new DirectedCycle(Digraph G)`, `hasCycle()` | **Must implement in Rust** (`algs4_rs::digraph::DirectedCycle`) |
| `BreadthFirstDirectedPaths` | `SAP.java` | `new BreadthFirstDirectedPaths(Digraph G, int s)`, `new BreadthFirstDirectedPaths(Digraph G, Iterable<Integer> sources)`, `hasPathTo(int v)`, `distTo(int v)` | **Must implement in Rust** (`algs4_rs::digraph::BreadthFirstDirectedPaths`) |
| `HashMap`, `HashSet`, `ArrayList` | `WordNet.java`, `SAP.java` | Standard map/set/list lookups | Maps directly to `std::collections::{HashMap, HashSet}` and `Vec` |
| `In`, `StdIn`, `StdOut` | `WordNet.java`, `TestSAP.java`, `TestOutcast.java` | CSV/line file reading | Replaced by `std::fs::File` + `BufRead::lines()` |

### 3.3 Your Implemented Solution

1. **[WordNet.java](../../Assignments/w07/WordNet/src/WordNet.java)** (191 lines):
   - **Bidirectional Synset Indexing**:
     - `HashMap<Integer, String> wnHshMap`: maps synset ID $\rightarrow$ full space-delimited synset string (for `sap()` return value).
     - `HashMap<String, Set<Integer>> revHshMap`: maps each individual noun $\rightarrow$ `HashSet<Integer>` of all synset IDs containing that noun (handling polysemy).
   - **Rooted DAG Verification**:
     - `hasCycle()` runs `new DirectedCycle(this.graph).hasCycle()`.
     - `hasUniqRoot()` iterates over all $x \in [0, V)$ and counts vertices whose adjacency iterator `!this.graph.adj(x).iterator().hasNext()` (outdegree 0), verifying `roots == 1`.
2. **[SAP.java](../../Assignments/w07/WordNet/src/SAP.java)** (168 lines):
   - **Immutability**: Clones `graph = new Digraph(G)` in the constructor so external mutations to the caller's `Digraph` do not affect `SAP`.
   - **LCA Computation (`calcLCADist`)**: Runs `BreadthFirstDirectedPaths` from `v` (`bfdpV`) and `w` (`bfdpW`), collects common ancestors where `bfdpV.hasPathTo(x) && bfdpW.hasPathTo(x)`, and finds the vertex minimizing `bfdpV.distTo(ca) + bfdpW.distTo(ca)`.
   - **Symmetric Query Cache**: Caches `(v, w)` and `(w, v)` results in `Map<String, Pair> cache` so consecutive calls to `length(v, w)` followed by `ancestor(v, w)` (or `Outcast`'s symmetric `distance(a, b)` / `distance(b, a)` calls) reuse the computed `Pair(ancestor, distance)` in $O(1)$ time!
3. **[Outcast.java](../../Assignments/w07/WordNet/src/Outcast.java)** (47 lines):
   - Computes total distance for each candidate noun and returns the maximum.
4. **Custom Test Harnesses**:
   - `TestWordNet.java`, `TestSAP.java`, `TestOutcast.java`.

---

## 4. Engineering Notes & Iteration Journey (from `notes.org`)

Your `notes.org` tracks 9 submissions (`74%` $\rightarrow$ `44%` $\rightarrow$ `88%` $\rightarrow$ `94%` $\rightarrow$ `98%` $\rightarrow$ `100%`):

- **Rooted DAG Validation Trap (`74%` $\rightarrow$ `88%`)**:
  - Checking only `!hasCycle()` is insufficient! A graph like `hypernyms3InvalidTwoRoots.txt` has no directed cycles (it is a valid DAG) but has **two** vertices with outdegree 0 (not a *rooted* DAG). Conversely, a cyclic graph with a tail can have exactly one vertex with outdegree 0 (`hypernyms6InvalidCycle+Path.txt`). Requiring **both** `!hasCycle() && hasUniqRoot()` passed all invalid-DAG corner tests.
- **Iterable Validation & `null` Elements (`88%` $\rightarrow$ `98%` $\rightarrow$ `100%`)**:
  - In `SAP`, `Iterable<Integer> v` can itself be `null`, can contain a `null` `Integer` element inside the iterable (`for (Integer u : v)`), or can be **empty** (0 vertices, in which case `length` and `ancestor` must return `-1` without throwing an exception!). Handling `u == null` and out-of-range vertices in `checkValidVertex` brought the final score to **100%**.

---

## 5. Rust (`std`) Re-Implementation Blueprint

1. **Shared `algs4_rs::digraph` Module**:
   - `Digraph`: `adj: Vec<Vec<usize>>`, `indegree: Vec<usize>`. Note that `outdegree(v)` is simply `self.adj[v].len()` in $O(1)$.
   - `DirectedCycle`: 3-state `Vec<u8>` (`0 = unvisited`, `1 = on_stack`, `2 = done`) DFS cycle detector.
   - `BreadthFirstDirectedPaths`: Multi-source BFS using `VecDeque<usize>` and `dist_to: Vec<u32>` (initialized to `u32::MAX`).
2. **Lockstep Bidirectional BFS Optimization in Rust**:
   - In `SAP.java`, `BreadthFirstDirectedPaths` explores the entire reachable subgraph from $v$ and $w$, and then `calcLCADist` scans all $V = 82,192$ vertices.
   - In Rust, you can implement both the direct `BreadthFirstDirectedPaths` port AND a **lockstep alternating BFS** that tracks the list of visited vertices (resetting only visited entries instead of allocating $O(V)$ arrays per query) and prunes BFS expansion as soon as the current BFS depth exceeds the best `min_dist` found so far!
   - Also in `Outcast`, exploit symmetry $\text{dist}(i, j) = \text{dist}(j, i)$ by computing only the upper triangle $j > i$, cutting `distance()` calls in half.
