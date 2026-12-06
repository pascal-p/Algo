# Week 6: Hash Tables & Symbol Table Applications

- **Course**: [Algorithms, Part I](../../README.md) — Princeton University (Coursera)
- **Week**: 6 of 6 (Part I Wrap-Up)
- **Topics**: Hash Tables (`Hash Functions`, `Separate Chaining`, `Linear Probing`) & Symbol Table Applications (`Sets`, `Dictionary Clients`, `Inverted Indexes`, `Sparse Vectors & Matrices`)
- **Programming Assignment**: *None* (Course Part I synthesis & interview problem review; `Assignment` points to empty placeholder [../../Assignments/w06/](../../Assignments/w06/))

---

## 1. Course Curriculum & Lectures

### 1.1 Module 01 — Hash Tables (`01 - Hash Tables/`)

Trades the ordered operations of Balanced BSTs (`min`, `max`, `floor`, `ceiling`, `rank`, `range`) for **$O(1)$ average-case** `put`, `get`, and `delete` via hashing under the Uniform Hashing Assumption.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Hash Functions**: Space-time tradeoff; modular hashing (`(key.hashCode() & 0x7fffffff) % M` to mask sign bit in Java!); Hornet's method for `String` ($31x + y$); custom `hashCode()` design recipe & `equals()` consistency contract; Birthday problem & Coupon Collector collisions | `01_01.png` |
| `02.mp4` | `01%20-%20Hash%20Tables/02.txt` | **Separate Chaining**: Array of $M$ linked lists (`SequentialSearchST<Key, Value>[]`); average chain length $\alpha = N / M$ ($\sim 3\text{--}5$); resizing to keep $\alpha = \Theta(1)$ | `02_01.png` |
| `03.mp4` | `03.txt` | **Linear Probing (Open Addressing)**: Parallel arrays `keys[M]` and `vals[M]` ($M > N$); probing `(i + 1) % M` on collision; primary clustering (Knuth's parking problem: average probes $\sim \frac{1}{2}\left(1 + \frac{1}{(1-\alpha)^2}\right)$ for miss, keeping load factor $\alpha = N/M \in [1/8, 1/2]$); rehashing cluster upon deletion | `03_01a.png`, `03_01b.png` |
| `04.mp4` | `04.txt` | **Context & Security**: Two-probe hashing, double hashing, cuckoo hashing; algorithmic complexity (DoS hash-flooding) attacks when an adversary crafts keys colliding into a single bucket ($O(N^2)$ degradation); why Java 8+ treeifies chains of length $\ge 8$ into Red-Black BSTs; cryptographic one-way hashes (SHA-256) vs. hash table functions | `04_01.png`, `Interview Questions Hash Tables.png` |

---

### 1.2 Module 02 — Symbol Table Applications (`02 - Symbol Table Applications/`)

Demonstrates how `SET` and `ST` abstractions power real-world data processing, indexing, and scientific computing.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Sets (`SET<Key>`)**: `Dedup` stream filter, `WhiteFilter` (allowlist) and `BlackFilter` (blocklist) clients | `01_01.png` |
| `02.mp4` | `02.txt` | **Dictionary Clients (`LookupCSV`)**: Configurable key-column / value-column CSV lookup tables (DNS, amino acid codons, stock tickers, DJIA data) | `02_01.png` |
| `03.mp4` | `03.txt` | **Indexing Clients**: `FileIndex` (word $\rightarrow$ `SET<File>`), `LookupIndex` / **Inverted Index** (`ST<String, Queue<String>>` mapping actors $\leftrightarrow$ movies for Kevin Bacon / bipartite graph queries), Concordance | `03_01.png` |
| `04.mp4` | `04.txt` | **Sparse Vectors & Matrices**: Representing an $N$-dimensional sparse vector as `HashST<Integer, Double>` (index $\rightarrow$ non-zero entry) and an $N \times N$ sparse matrix as an array of `SparseVector[]`. Reduces matrix-vector multiplication (`A * x`, e.g., Google PageRank web graph) from $\Theta(N^2)$ to **$\Theta(\text{nnz})$ linear time**! | `04_01.png` |

#### Symbol Table Implementations Master Comparison

| Implementation | Worst-Case Search | Worst-Case Insert | Worst-Case Delete | Avg Search | Avg Insert | Avg Delete | Ordered Ops? | Key Interface |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Sequential Search (Unordered List)** | $N$ | $N$ | $N$ | $N/2$ | $N$ | $N/2$ | No | `equals()` |
| **Binary Search (Ordered Array)** | $\lg N$ | $N$ | $N$ | $\lg N$ | $N/2$ | $N/2$ | **Yes** | `compareTo()` |
| **BST (Unbalanced)** | $N$ | $N$ | $N$ | $1.39 \lg N$ | $1.39 \lg N$ | $\Theta(\sqrt{N})$ | **Yes** | `compareTo()` |
| **2-3 Tree / Left-Leaning Red-Black BST** | $2 \lg N$ | $2 \lg N$ | $2 \lg N$ | $1.00 \lg N$ | $1.00 \lg N$ | $1.00 \lg N$ | **Yes** | `compareTo()` |
| **Separate Chaining Hash Table** | $\lg N^*$ | $\lg N^*$ | $\lg N^*$ | $3\text{--}5$ | $3\text{--}5$ | $3\text{--}5$ | No | `equals()` + `hashCode()` |
| **Linear Probing Hash Table** | $\lg N^*$ | $\lg N^*$ | $\lg N^*$ | $3\text{--}5$ | $3\text{--}5$ | $3\text{--}5$ | No | `equals()` + `hashCode()` |

*(\* Under uniform hashing assumption)*

---

### 1.3 Local Course Resources

- **Lecture Slides**:
  - `01_Hash_Tables.pdf`
  - `02_Searching_Applications.pdf`
- **Precept & Exam Review Notes (`../Resources/`)**:
  - `cm14-TestHash.pdf` — Precept notes on Hash Tables and Part I Final Review
- **Interview Questions**:
  - `Interview Questions Hash Tables.png`:
    1. **4-Sum**: Given an array of $n$ integers, determine if there exist distinct indices $i, j, k, l$ such that $a[i] + a[j] = a[k] + a[l]$ in $O(n^2)$ expected time using a hash table of pair sums.
    2. **Olympic Athletes (`equals` / `hashCode` bug)**: Diagnosing why overriding `equals(OlympicAthlete that)` instead of `equals(Object that)` or mutating fields of a key after insertion breaks `HashSet` / `HashMap`.

---

## 2. Rust (`std`) Context & Bridge to Part II

While Week 6 has no standalone programming assignment, its concepts are heavily used throughout **Part II** (`w7` WordNet, `w9` Baseball Elimination, `w10` Boggle):
- **Java vs. Rust Hash Tables**:
  - In Part II Java assignments, you used `java.util.HashMap` and `java.util.HashSet` for vertex/noun indexing (`WordNet`, `SAP`, `BaseballElimination`, `BoggleSolver`).
  - In Rust's `std::collections`, `HashMap<K, V>` and `HashSet<K>` use **SwissTable** (`hashbrown`, quadratic/SIMD open addressing with 1-byte control tags) and **SipHash-1-3** by default (which automatically defends against the hash-flooding DoS attacks discussed in Lecture `04.mp4`!).
  - Key trait equivalents in Rust: Java's `equals()` + `hashCode()` contract corresponds directly to Rust's `#[derive(PartialEq, Eq, Hash)]`.
