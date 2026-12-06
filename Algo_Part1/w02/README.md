# Week 2: Stacks and Queues, Elementary Sorts & Deques and Randomized Queues

- **Course**: [Algorithms, Part I](../../README.md) — Princeton University (Coursera)
- **Week**: 2 of 6 (Part I)
- **Topics**: Fundamental Collections (`Stacks`, `Queues`, `Bags`, `Generics`, `Iterators`) & Elementary Sorting (`Selection`, `Insertion`, `Shellsort`, `Shuffling`, `Convex Hull`)
- **Programming Assignment**: [Deques and Randomized Queues](../../Assignments/w02/) (`Assign -> ../../Algo_Assign/w2`)
- **Final Score**: **100 / 100** (Correctness: `43/43`, Memory: `114/114`, Timing: `193/193`)

---

## 1. Course Curriculum & Lectures

### 1.1 Module 01 — Stacks and Queues (`01 - Stacks and Queues/`)

Covers linked-list vs. resizing-array implementations of fundamental LIFO/FIFO collections, amortized analysis, parameterization (generics), and the `Iterable` / `Iterator` design pattern.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Stacks**: API, singly linked-list implementation ($O(1)$ worst-case time, 40 bytes/node in 64-bit Java), fixed-capacity array implementation | `01_02_Stack_Impl_Single_Linked_List.png`, `01_02_Stack_Impl_Array.png` |
| `02.mp4` | `02.txt` | **Resizing Arrays**: Repeated doubling when full (`2 * cap`), halving at **one-quarter full** (`sz == cap / 4` $\rightarrow$ `cap / 2`) to avoid thrashing; $O(1)$ amortized cost; avoiding reference **loitering** (`s[n] = null`) | `02_01.png` |
| `03.mp4` | `03.txt` | **Queues**: FIFO linked-list (`first` and `last` pointers) & circular resizing array (`head` and `tail` modulo capacity) | `03_01.png`, `03_02.png` |
| `04.mp4` | `04.txt` | **Generics**: Parameterized types `<Item>`, Java's covariant array prohibition (`(Item[]) new Object[cap]`), autoboxing overhead | `04_01_Generic_Stack_Parameterized.png`, `04_02_Generic_Stack_with_Array_Impl.png` |
| `05.mp4` | `05.txt` | **Iterators**: `Iterable<Item>` and `Iterator<Item>` (`hasNext()`, `next()`), `Bag` data structure | `05_01_Iter_LinkedList.png`, `05_02_Iter_Array.png` |
| `06.mp4` | `06.txt` | **Applications**: Dijkstra's two-stack arithmetic expression evaluator, JVM stack frames | `06_01a.png`, `TODO_Interview_Questions.png` |

---

### 1.2 Module 02 — Elementary Sorts (`02 - Elementary Sorts/`)

Introduces total orders, `Comparable<Item>` callbacks, loop invariants, elementary sorting algorithms, Knuth shuffling, and Graham scan for the Convex Hull.

| Lecture Video | Subtitle Transcript | Core Concepts Covered | Visual Captures |
| :--- | :--- | :--- | :--- |
| `01.mp4` | `01.txt` | **Rules of the Game**: Callbacks via `Comparable.compareTo()`, total order axioms (antisymmetry, transitivity, totality), `less()` and `exch()` abstractions | `01-03_Total_Order.png`, `01-06_Sorting_Abstractions_less_exch.png` |
| `02.mp4` | `02.txt` | **Selection Sort**: Always $\sim N^2 / 2$ compares and exactly $N$ exchanges regardless of input order | `02_01a_SelectSort_Invariants.png`, `02_02d_SelectSort_Analysis.png` |
| `03.mp4` | `03.txt` | **Insertion Sort**: $\sim N^2 / 4$ compares/exchanges on average; $N - 1$ compares and $0$ exchanges on sorted input; linear time $O(N + k)$ on partially sorted arrays with $k$ inversions | `03_01a_InsertSort_Invariants.png`, `03_01f_InsertSort_Partial_Order.png` |
| `04.mp4` | `04.txt` | **Shellsort**: $h$-sorting via stride insertion sort; Knuth's $3x + 1$ increment sequence ($1, 4, 13, 40, \dots$) gives $O(N^{3/2})$ worst-case and $\sim N (\lg N)^2$ in practice | `04_01a_ShellSort_Overview.png`, `04_01e_ShellSort_Impl.png` |
| `05.mp4` | `05.txt` | **Shuffling**: **Knuth (Fisher-Yates) Shuffle** in $\Theta(N)$ time by swapping `i` with uniform random integer in $[0, i]$ (or $[i, n-1]$) | `05_01c_Shuffling_Impl.png`, `05_01d_Shuffling_War_Story.png` |
| `06.mp4` | `06.txt` | **Convex Hull (Graham Scan)**: Sort points by lowest $y$-coordinate, sort by polar angle, push onto stack using counterclockwise (`ccw`) signed-area determinant | `06_02c_ConvexHull_ccw_Impl.png`, `06_03a_ConvexHull_Impl.png` |

---

### 1.3 Local Course Resources

- **Lecture Slides**:
  - `w2_Stacks_and_Queues.pdf`
  - `w2_Elementary_Sorts.pdf`
- **Supplementary Course Notes (`../Resources/`)**:
  - `cm04-amortization-queues-post.pdf` — Precept notes on amortized analysis, Deque, and RandomizedQueue
- **Interview Questions**:
  - `01 - Stacks and Queues/TODO_Interview_Questions.png` (Queue with two stacks, Stack with max)
  - `02 - Elementary Sorts/TODO_Interview_Questions.png` (Intersection of two sets, Permutation, Dutch National Flag)

---

## 2. Programming Assignment: Deques and Randomized Queues

- **Assignment Directory**: [../../Assignments/w02/](../../Assignments/w02/) (symlinked via `Assignment`)
- **Official Spec & FAQ**: [README.md](../../Assignments/w02/README.md) | [FAQ_Queues.md](../../Assignments/w02/FAQ_Queues.md)

### 2.1 Problem Statement & Required APIs

Implement two generic, iterable collection data types from scratch (without using `java.util.*` collections or `algs4` collections) and a client program:

1. **`Deque<Item>`** (Double-ended queue):
   - Must support `addFirst`, `addLast`, `removeFirst`, `removeLast`, `isEmpty`, `size` in **$O(1)$ worst-case time**.
   - Memory: at most $48n + 192$ bytes for $n$ items.
2. **`RandomizedQueue<Item>`**:
   - Items removed (`dequeue()`) or sampled (`sample()`) are chosen **uniformly at random**.
   - Must support all non-iterator operations in **$O(1)$ amortized time**.
   - `iterator()` must return an **independent** random-order iterator in $O(n)$ construction time and $O(1)$ worst-case `next()`/`hasNext()`.
3. **`Permutation` client**:
   - Takes command-line integer $k$, reads strings from `StdIn`, and prints exactly $k$ of them uniformly at random without replacement.

---

## 3. Codebase & Dependency Mapping (Starter vs. `algs4.jar` vs. Your Implementation)

### 3.1 Provided in Starter Bundle

- Only test input files in `res/`: `distinct.txt`, `duplicates.txt`, `permutation4.txt`–`permutation10.txt`, `tinyTale.txt`, `mediumTale.txt`, `tale.txt`.
- **Zero starter Java classes** — all three required classes were written from scratch.

### 3.2 External Dependencies (`algs4.jar` & `java.util`)

| Imported Class | Used In | Exact Methods Called | Category for Rust Port |
| :--- | :--- | :--- | :--- |
| `java.util.Iterator` | `Deque.java`, `RandomizedQueue.java`, `YaQueue.java` | `hasNext()`, `next()`, `remove()` | Maps directly to Rust `std::iter::Iterator` / `IntoIterator` |
| `StdRandom` | `RandomizedQueue.java` | `StdRandom.uniform(int n)`, `StdRandom.shuffle(int[] a)` | **Lightweight PRNG + Fisher-Yates slice shuffle in Rust** |
| `StdIn`, `StdOut` | `Permutation.java` | `isEmpty()`, `readString()`, `println()` | Replaced by `std::io::stdin()` whitespace token iterator |

### 3.3 Your Implemented Solution

1. **[Deque.java](../../Assignments/w02/Queues/src/Deque.java)** (366 lines):
   - **Data Structure**: Doubly linked list with `Node first`, `Node last`, and `int sz`, where each `Node` holds `Item item`, `Node next`, and `Node prev`.
   - **Operations**: `addFirst` and `addLast` delegate to `addHelper`; `removeFirst` and `removeLast` delegate to `removeHelper`, explicitly nulling `current.item = null`, `current.next = null`, `current.prev = null`, and handling the singleton-to-empty boundary (`if (this.sz == 0) last = null` / `first = null`).
   - **Unit Testing**: Comprehensive `main()` test suite (`assertInsertFirstEmptyDeque`, `assertRmFirstFromSingletonDeque`, `assertAddMultiInsertFirstEmptyDeque`, `assertRmLastFromDeque`, `assertOneToN`).
2. **[RandomizedQueue.java](../../Assignments/w02/Queues/src/RandomizedQueue.java)** (247 lines):
   - **Data Structure**: Resizing array `Item[] q` (initial `cap = 4`) with `int sz`.
   - **$O(1)$ Random Dequeue Trick**: Instead of shifting elements or maintaining circular `head`/`tail` indices, `dequeue()` selects `int ix = StdRandom.uniform(this.sz)`, saves `q[ix]`, and calls `swap(ix)` which overwrites `q[ix] = q[sz - 1]`, nulls `q[sz - 1] = null` (preventing loitering), and decrements `sz`.
   - **Amortized Resizing**: Doubles capacity (`resize(2 * cap)`) when `sz == cap`, and halves capacity (`resize(cap / 2)`) when `sz == cap / 4` (with guard `if (newCap == 0) return;`).
   - **Independent Random Iterator**: `QueueIterator` allocates `int[] ixes = new int[sz]` ($0 \dots sz - 1$) and calls `StdRandom.shuffle(ixes)` on construction, so multiple concurrent iterators traverse `q` in independent random orders without mutating `q`.
3. **[Permutation.java](../../Assignments/w02/Queues/src/Permutation.java)** (38 lines):
   - Reads tokens from `StdIn` into `RandomizedQueue<String>` and dequeues $k$ times.
4. **Experimental / Intermediate Files**:
   - **`YaQueue.java`** (182 lines): Your initial circular ring-buffer FIFO queue prototype (`head`, `tail`, modulo wrap-around) used to test array resizing before building `RandomizedQueue`.
   - **`RandomizedQueue.java.BAK`**: Earlier iteration that carried over `head`/`tail` from `YaQueue` before simplifying to swap-with-last.

---

## 4. Engineering Notes & Iteration Journey (from `notes.org`)

Your `notes.org` (15,069 lines) records a rich debugging journey across 4 days (`53%` $\rightarrow$ `73%` $\rightarrow$ `81%` $\rightarrow$ `93%` $\rightarrow$ `96%` $\rightarrow$ `100%`):

- **Loitering & Memory Benchmarks (`53%` $\rightarrow$ `73%`)**:
  - Early `Deque` removal left dangling references in `first.prev` or `last.next` after removing a node, causing the autograder's 64-bit memory profiler to detect retained objects ($O(n)$ leak on add/remove cycles). Fixing `first.prev = null`, `last.next = null`, and `current.item = null` resolved the memory tests (`114/114` passed, exactly $40n + 40$ bytes).
- **Simplifying `RandomizedQueue` from Ring Buffer to Swap-with-Last (`81%` $\rightarrow$ `96%`)**:
  - Initially, `RandomizedQueue` inherited `head` and `tail` pointers from `YaQueue`. Because random removal left holes inside `[head, tail]`, maintaining contiguity was complex and error-prone. Realizing that internal array order is irrelevant for a `RandomizedQueue` allowed replacing `head`/`tail` with a single `sz` counter and swapping the randomly chosen index `ix` with `q[sz - 1]`.
- **The `cap = 0` Resizing Bug (`96%` $\rightarrow$ `100%`)**:
  - When dequeuing the last element (`sz == 0`), `sz == cap / 4` triggered when `cap` had shrunk to `1` (`1 / 4 == 0`), calling `resize(0)`. A subsequent `enqueue` then called `resize(2 * 0) == 0`, throwing `ArrayIndexOutOfBoundsException`! Adding `if (newCap == 0) return;` in `resize()` immediately brought the score to **100%**.

---

## 5. Rust (`std`) Re-Implementation Blueprint

1. **`Deque<T>` in Safe vs. Unsafe/Index Rust**:
   - Doubly linked lists with raw pointers are famously tricky in safe Rust due to aliasing rules (`Rc<RefCell<Node<T>>>` adds reference-counting overhead, whereas `NonNull<Node<T>>` requires `unsafe` blocks like `std::collections::LinkedList`).
   - **Two Idiomatic Options for Your Rust Port**:
     - **Option 1 (Index-Arena Doubly Linked List — 100% Safe Rust)**: Store nodes in a `Vec<Slot<T>>` with a free-list head index, where `next: Option<usize>` and `prev: Option<usize>` are array indices. Gives $O(1)$ worst-case `add_first`/`add_last`/`remove_first`/`remove_last` with zero `unsafe`!
     - **Option 2 (`NonNull<Node<T>>`)**: Classic pointer-based doubly linked list matching `Deque.java` node-for-node, with `Drop` implementation to free nodes.
2. **`RandomizedQueue<T>` in Rust**:
   - Backing store: `Vec<T>` (or `Box<[MaybeUninit<T>]>` if manually managing doubling/halving at $1/4$ capacity).
   - Note that `Vec::swap_remove(ix)` in Rust's `std::vec::Vec` implements **the exact swap-with-last algorithm** (`q[ix] = q[sz - 1]; sz--`) you wrote in `RandomizedQueue.java`!
3. **`Permutation` Bonus (Reservoir Sampling in $O(k)$ Memory)**:
   - While enqueuing all $N$ strings achieves 100%, in Rust you can also implement **Knuth's Reservoir Sampling**: keep a `RandomizedQueue` of max size $k$; for the $i$-th token read ($i > k$), replace a random item in the queue with probability $k / i$.
