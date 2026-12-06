# Programming Assignment 1: WordNet

**WORDNET** | Spec | [FAQ](./FAQ_WordNet.md) | Project

---

WordNet is a semantic lexicon for the English language that computational linguists and cognitive scientists use extensively. For example, WordNet was a key component in IBM’s Jeopardy-playing Watson computer system. WordNet groups words into sets of synonyms called *synsets*. For example, *{ AND circuit, AND gate }* is a synset that represent a logical gate that fires only when all of its inputs fire. WordNet also describes semantic relationships between synsets. One such relationship is the *is-a* relationship, which connects a *hyponym* (more specific synset) to a *hypernym* (more general synset). For example, the synset *{ gate, logic gate }* is a hypernym of *{ AND circuit, AND gate }* because an AND gate is a kind of logic gate.

**The WordNet digraph.** Your first task is to build the WordNet digraph: each vertex *v* is an integer that represents a synset, and each directed edge *v*→*w* represents that *w* is a hypernym of *v*. The WordNet digraph is a *rooted DAG*: it is acyclic and has one vertex—the *root*—that is an ancestor of every other vertex. However, it is not necessarily a tree because a synset can have more than one hypernym. A small subgraph of the WordNet digraph appears below.

```mermaid
flowchart BT
    event["event"]
    happening["happening<br/>occurrence<br/>occurrent<br/>natural_event"]
    miracle1["miracle"]
    act["act<br/>human_action<br/>human_activity"]
    group_action["group_action"]

    change1["change<br/>alteration<br/>modification"]
    miracle2["miracle"]
    forfeit["forfeit<br/>forfeiture<br/>sacrifice"]
    action["action"]

    damage["damage<br/>harm<br/>impairment"]
    transition["transition"]
    increase["increase"]
    resistance["resistance<br/>opposition"]
    change2["change"]
    transgression["transgression"]

    leap["leap<br/>jump<br/>saltation"]
    jump_leap["jump<br/>leap"]
    demotion["demotion"]
    motion["motion<br/>movement<br/>move"]
    variation["variation"]

    locomotion["locomotion<br/>travel"]
    descent["descent"]
    run["run<br/>running"]
    jump_para["jump<br/>parachuting"]
    dash["dash<br/>sprint"]

    happening --> event
    miracle1 --> event
    act --> event
    group_action --> event
    group_action --> act

    change1 --> happening
    miracle2 --> happening
    forfeit --> act
    action --> act

    damage --> change1
    transition --> change1
    increase --> change1
    resistance --> action
    change2 --> action
    transgression --> action

    leap --> transition
    jump_leap --> increase
    demotion --> change2
    motion --> change2
    variation --> change2

    locomotion --> motion
    descent --> motion
    run --> locomotion
    jump_para --> descent
    dash --> run
```

**The WordNet input file formats.** We now describe the two data files that you will use to create the WordNet digraph. The files are in *comma-separated values* (CSV) format: each line contains a sequence of fields, separated by commas.

- *List of synsets.* The file `synsets.txt` contains all noun synsets in WordNet, one per line. Line *i* of the file (counting from 0) contains the information for synset *i*. The first field is the synset *id*, which is always the integer *i*; the second field is the synonym set (or *synset*); and the third field is its dictionary definition (or *gloss*), which is not relevant to this assignment.

  ```text
  % more synsets.txt            synset
  ⋮                              │
  34,AIDS acquired_immune_deficiency_syndrome,a serious (often fatal) disease of the immune system
  35,ALGOL,a programming language used to express computer programs as algorithms
  (36),AND_circuit AND_gate,a circuit in a computer that fires only when all of its inputs fire
   │37,APC,a drug combination found in some over-the-counter headache remedies
   │38,ASCII_character,any member of the standard code for representing characters by binary numbers
  id39,ASCII_character_set,(computer science) 128 characters that make up the ASCII coding scheme
    40,ASCII_text_file,a text file that contains only ASCII characters without special formatting
    41,ASL American_sign_language,the sign language used in the United States
    42,AWOL,(one who is away or absent without leave)
  ⋮            └──────────────────┬──────────────────┘
                                gloss
  ```

  For example, line 36 means that the synset `{ AND_circuit, AND_gate }` has an id number of 36 and its gloss is `a circuit in a computer that fires only when all of its inputs fire`. The individual nouns that constitute a synset are separated by spaces. If a noun contains more than one word, the underscore character connects the words (and not the space character).

- *List of hypernyms.* The file `hypernyms.txt` contains the hypernym relationships. Line *i* of the file (counting from 0) contains the hypernyms of synset *i*. The first field is the synset id, which is always the integer *i*; subsequent fields are the id numbers of the synset’s hypernyms.

  ```text
  % more hypernyms.txt
  ⋮
  34,[47569,48084]
  35,39983   │
  (36),42338 │
   │37,53717 └─ hypernyms
   │38,28591
  id39,28597
    40,76057
    41,70206
    42,18793
  ⋮
  ```

  For example, line 36 means that synset 36 (`AND_circuit AND_gate`) has 42338 (`gate logic_gate`) as its only hypernym. Line 34 means that synset 34 (`AIDS acquired_immune_deficiency_syndrome`) has two hypernyms: 47569 (`immunodeficiency`) and 48084 (`infectious_disease`).

**WordNet data type.** Implement an immutable data type `WordNet` with the following API:

```java
public class WordNet {

    // constructor takes the name of the two input files
    public WordNet(String synsets, String hypernyms)

    // returns all WordNet nouns
    public Iterable<String> nouns()

    // is the word a WordNet noun?
    public boolean isNoun(String word)

    // distance between nounA and nounB (defined below)
    public int distance(String nounA, String nounB)

    // a synset (second field of synsets.txt) that is the common ancestor of nounA and nounB
    // in a shortest ancestral path (defined below)
    public String sap(String nounA, String nounB)

    // do unit testing of this class
    public static void main(String[] args)
}
```

*Corner cases.* Throw an `IllegalArgumentException` in the following situations:

- Any argument to the constructor or an instance method is `null`
- The input to the constructor does not correspond to a rooted DAG.
- Any of the noun arguments in `distance()` or `sap()` is not a WordNet noun.

You may assume that the input files are in the specified format.

*Performance requirements.* Your data type should use space linear in the input size (size of synsets and hypernyms files). The constructor should take time linearithmic (or better) in the input size. The method `isNoun()` should run in time logarithmic (or better) in the number of nouns. The methods `distance()` and `sap()` should run in time linear in the size of the WordNet digraph. For the analysis, assume that the number of nouns per synset is bounded by a constant.

**Shortest ancestral path.** An *ancestral path* between two vertices *v* and *w* in a digraph is a directed path from *v* to a common ancestor *x*, together with a directed path from *w* to the same ancestor *x*. A *shortest ancestral path* is an ancestral path of minimum total length. We refer to the common ancestor in a shortest ancestral path as a *shortest common ancestor*. Note also that an ancestral path is a path, but not a directed path.

```mermaid
flowchart BT
    subgraph Left["v = 3, w = 10 | shortest ancestral path: 3–1–5–9–10 | length: 4 | sca: 1"]
        direction BT
        v0(("0"))
        v1(("1"))
        v2(("2"))
        v3(("3"))
        v4(("4"))
        v5(("5"))
        v6(("6"))
        v7(("7"))
        v8(("8"))
        v9(("9"))
        v10(("10"))
        v11(("11"))

        v3 --> v1
        v10 --> v9
        v9 --> v5
        v5 --> v1
        v1 --> v0
        v2 --> v0
        v4 --> v1
        v6 --> v3
        v7 --> v3
        v8 --> v5
        v11 --> v9

        style v1 fill:#222,color:#fff,stroke:#222
        style v3 fill:#ccc,stroke:#222
        style v10 fill:#ccc,stroke:#222
        linkStyle 0,1,2,3 stroke:#d32f2f,stroke-width:2.5px
    end

    subgraph Right["v = 1, w = 5 | ancestral path: 1–2–3–4–5 | shortest: 1–0–5 | length: 2 | sca: 0"]
        direction BT
        r0(("0"))
        r1(("1"))
        r2(("2"))
        r3(("3"))
        r4(("4"))
        r5(("5"))

        r1 --> r0
        r5 --> r0
        r1 --> r2
        r2 --> r3
        r3 --> r4
        r4 --> r5

        style r0 fill:#222,color:#fff,stroke:#222
        style r1 fill:#fdba74,stroke:#222
        style r5 fill:#fdba74,stroke:#222
        linkStyle 11,12 stroke:#d97706,stroke-width:2.5px
    end
```

We generalize the notion of shortest common ancestor to *subsets of vertices*. A shortest ancestral path of two subsets of vertices *A* and *B* is a shortest ancestral path over all pairs of vertices *v* and *w*, with *v* in *A* and *w* in *B*. The figure (`digraph25.txt`) below shows an example in which, for two subsets, red and blue, we have computed several (but not all) ancestral paths, including the shortest one.

```mermaid
flowchart BT
    v0(("0"))
    v1(("1"))
    v2(("2"))
    v3(("3"))
    v4(("4"))
    v5(("5"))
    v6(("6"))
    v7(("7"))
    v8(("8"))
    v9(("9"))
    v10(("10"))
    v11(("11"))
    v12(("12"))
    v13(("13"))
    v14(("14"))
    v15(("15"))
    v16(("16"))
    v17(("17"))
    v18(("18"))
    v19(("19"))
    v20(("20"))
    v21(("21"))
    v22(("22"))
    v23(("23"))
    v24(("24"))

    v13 --> v7
    v7 --> v3
    v16 --> v9
    v9 --> v3

    v1 --> v0
    v2 --> v0
    v3 --> v1
    v4 --> v1
    v5 --> v2
    v6 --> v2
    v8 --> v3
    v10 --> v5
    v11 --> v5
    v12 --> v5
    v14 --> v7
    v15 --> v9
    v17 --> v10
    v18 --> v10
    v19 --> v12
    v20 --> v12
    v21 --> v15
    v21 --> v16
    v22 --> v16
    v23 --> v20
    v24 --> v20

    style v3 fill:#222,color:#fff,stroke:#222
    style v13 fill:#bfdbfe,stroke:#222
    style v23 fill:#bfdbfe,stroke:#222
    style v24 fill:#bfdbfe,stroke:#222
    style v6 fill:#fecaca,stroke:#222
    style v16 fill:#fecaca,stroke:#222
    style v17 fill:#fecaca,stroke:#222
    linkStyle 0,1,2,3 stroke:#d32f2f,stroke-width:2.5px
```

- `A = { 13, 23, 24 }`, `B = { 6, 16, 17 }`
- ancestral path: `13–7–3–1–0–2–6`
- ancestral path: `23–20–12–5–10–17`
- ancestral path: `23–20–12–5–2–6`
- **shortest ancestral path:** `13–7–3–9–16`
- **associated length:** `4`
- **shortest common ancestor:** `3`

**SAP data type.** Implement an immutable data type `SAP` with the following API:

```java
public class SAP {

    // constructor takes a digraph (not necessarily a DAG)
    public SAP(Digraph G)

    // length of shortest ancestral path between v and w; -1 if no such path
    public int length(int v, int w)

    // a common ancestor of v and w that participates in a shortest ancestral path; -1 if no such path
    public int ancestor(int v, int w)

    // length of shortest ancestral path between any vertex in v and any vertex in w; -1 if no such path
    public int length(Iterable<Integer> v, Iterable<Integer> w)

    // a common ancestor that participates in shortest ancestral path; -1 if no such path
    public int ancestor(Iterable<Integer> v, Iterable<Integer> w)

    // do unit testing of this class
    public static void main(String[] args)
}
```

*Corner cases.* Throw an `IllegalArgumentException` in the following situations:

- Any argument is `null`
- Any vertex argument is outside its prescribed range
- Any iterable argument contains a `null` item

*Performance requirements.* All methods (and the constructor) should take time at most proportional to *E* + *V* in the worst case, where *E* and *V* are the number of edges and vertices in the digraph, respectively. Your data type should use space proportional to *E* + *V*.

**Test client.** The following test client takes the name of a digraph input file as a command-line argument, constructs the digraph, reads in vertex pairs from standard input, and prints out the length of the shortest ancestral path between the two vertices and a common ancestor that participates in that path:

```java
public static void main(String[] args) {
    In in = new In(args[0]);
    Digraph G = new Digraph(in);
    SAP sap = new SAP(G);
    while (!StdIn.isEmpty()) {
        int v = StdIn.readInt();
        int w = StdIn.readInt();
        int length   = sap.length(v, w);
        int ancestor = sap.ancestor(v, w);
        StdOut.printf("length = %d, ancestor = %d\n", length, ancestor);
    }
}
```

Here is a sample execution:

```text
% cat digraph1.txt             % java-algs4 SAP digraph1.txt
13                             3 11
11                             length = 4, ancestor = 1
 7  3
 8  3                          9 12
 3  1                          length = 3, ancestor = 5
 4  1
 5  1                          7 2
 9  5                          length = 4, ancestor = 0
10  5
11 10                          1 6
12 10                          length = -1, ancestor = -1
 1  0
 2  0
```

**Measuring the semantic relatedness of two nouns.** Semantic relatedness refers to the degree to which two concepts are related. Measuring semantic relatedness is a challenging problem. For example, you consider *George W. Bush* and *John F. Kennedy* (two U.S. presidents) to be more closely related than *George W. Bush* and *chimpanzee* (two primates). It might not be clear whether *George W. Bush* and *Eric Arthur Blair* are more related than two arbitrary people. However, both *George W. Bush* and *Eric Arthur Blair* (a.k.a. George Orwell) are famous communicators and, therefore, closely related.

We define the semantic relatedness of two WordNet nouns *x* and *y* as follows:

- *A* = set of synsets in which *x* appears
- *B* = set of synsets in which *y* appears
- *distance*(*x*, *y*) = length of shortest ancestral path of subsets *A* and *B*
- *sca*(*x*, *y*) = a shortest common ancestor of subsets *A* and *B*

This is the notion of distance that you will use to implement the `distance()` and `sap()` methods in the `WordNet` data type.

```mermaid
flowchart BT
    n0((" "))
    n1((" "))
    n2((" "))
    n3(("noun3<br/>noun6"))
    n4((" "))
    n5((" "))
    n6(("noun2"))
    n7((" "))
    n8((" "))
    n9((" "))
    n10((" "))
    n11((" "))
    n12((" "))
    n13(("noun1<br/>noun4"))
    n14((" "))
    n15(("noun2<br/>noun5"))
    n16(("noun2"))
    n17((" "))
    n18((" "))
    n19((" "))
    n20((" "))
    n21((" "))
    n22(("noun1<br/>noun6"))
    n23(("noun1<br/>noun7<br/>noun9"))

    n13 --> n7
    n7 --> n3
    n15 --> n9
    n9 --> n3

    n1 --> n0
    n2 --> n0
    n3 --> n1
    n4 --> n1
    n5 --> n2
    n6 --> n2
    n8 --> n3
    n10 --> n5
    n11 --> n5
    n12 --> n5
    n14 --> n7
    n16 --> n10
    n17 --> n10
    n18 --> n12
    n19 --> n12
    n20 --> n14
    n20 --> n15
    n21 --> n15
    n22 --> n18
    n22 --> n19
    n23 --> n19

    style n3 fill:#9ca3af,stroke:#222
    style n6 fill:#fecaca,stroke:#222
    style n15 fill:#fecaca,stroke:#222
    style n16 fill:#fecaca,stroke:#222
    style n13 fill:#bfdbfe,stroke:#222
    style n22 fill:#bfdbfe,stroke:#222
    style n23 fill:#bfdbfe,stroke:#222
    linkStyle 0,1,2,3 stroke:#d32f2f,stroke-width:2.5px
```

- `distance(noun1, noun2) = 4`
- `sca(noun1, noun2) = {noun3, noun6}`

**Outcast detection.** Given a list of WordNet nouns $x_1, x_2, \dots, x_n$, which noun is the least related to the others? To identify an *outcast*, compute the sum of the distances between each noun and every other one:

$$d_i = \text{distance}(x_i, x_1) + \text{distance}(x_i, x_2) + \dots + \text{distance}(x_i, x_n)$$

and return a noun $x_t$ for which $d_t$ is maximum. Note that $\text{distance}(x_i, x_i) = 0$, so it will not contribute to the sum.

Implement an immutable data type `Outcast` with the following API:

```java
public class Outcast {
    public Outcast(WordNet wordnet)         // constructor takes a WordNet object
    public String outcast(String[] nouns)   // given an array of WordNet nouns, return an outcast
    public static void main(String[] args)  // see test client below
}
```

Assume that argument to `outcast()` contains only valid wordnet nouns (and that it contains at least two such nouns).

The following test client takes from the command line the name of a synset file, the name of a hypernym file, followed by the names of outcast files, and prints out an outcast in each file:

```java
public static void main(String[] args) {
    WordNet wordnet = new WordNet(args[0], args[1]);
    Outcast outcast = new Outcast(wordnet);
    for (int t = 2; t < args.length; t++) {
        In in = new In(args[t]);
        String[] nouns = in.readAllStrings();
        StdOut.println(args[t] + ": " + outcast.outcast(nouns));
    }
}
```

Here is a sample execution:

```text
% cat outcast5.txt
horse zebra cat bear table

% cat outcast8.txt
water soda bed orange_juice milk apple_juice tea coffee

% cat outcast11.txt
apple pear peach banana lime lemon blueberry strawberry mango watermelon potato

% java-algs4 Outcast synsets.txt hypernyms.txt outcast5.txt outcast8.txt outcast11.txt
outcast5.txt: table
outcast8.txt: bed
outcast11.txt: potato
```

**Analysis of running time (optional).** Analyze the effectiveness of your approach to this problem by giving estimates of its time requirements.

- Give the order of growth of the *worst-case* running time of the `length()` and `ancestor()` methods in `SAP` as a function of the number of vertices *V* and the number of edges *E* in the digraph.
- Give the order of growth of the *best-case* running time of the same methods.

**Web submission.** Submit a .zip file containing `WordNet.java`, `SAP.java`, `Outcast.java`, any other supporting files (excluding `algs4.jar`). You may not call any library functions except those in `java.lang`, `java.util`, and `algs4.jar`.

---

*This assignment was developed by Alina Ene and Kevin Wayne.*  
*Copyright © 2006.*

---
Citations

  1. https://www.solutioninn.com/study-help/questions/problems-goal-find-the-shortest-common-ancestor-of-a-digraph-673475
  2. https://michael0905.github.io/2017/03/28/wordnet/
  3. https://github.com/czs108/Coursera-Algorithms
  4. https://www.cnblogs.com/mingyueanyao/p/9166441.html
  5. https://blog.csdn.net/weixin_38206454/article/details/103014870
  6. https://github.com/congchan/algs4
  7. https://blog.csdn.net/liuweiran900217/article/details/22603325
  8. https://usermanual.wiki/Document/A0620instructions.1697661878.pdf
  9. https://learncoding.sellfy.store/p/program-7-graphs-wordnet-solved/
  10. https://github.com/Chi-Chu319/WordNet

---
<p><sub><em>2026, Corto Inc</sub></em></p>
