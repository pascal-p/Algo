# Programming Assignment 5: FAQ

**KD-TREES** | [Spec](./README.md) | FAQ | Project

---

## Personalized Feedback

**How can I get personalized feedback on this assignment?** In addition to the autograder feedback (available for free via Coursera platform), you can pay to have a teaching assistant read and provide personalized feedback on your submission at codePost.

- This service includes feedback on correctness (e.g. to help you pinpoint why you are failing a test, and how to fix the problem) and code quality (e.g. to help you write more human-readable and maintainable code) from experienced reviewers who are trained specifically to provide feedback on assignments in this course.
- The goals of the service are to help you better understand the assignment and develop the skills necessary to work as a professional software engineer.
- codePost is a service, started by former Princeton students, that connects qualified code reviewers with Coursera students.

## Frequently Asked Questions

**What should I do if a point has the same x-coordinate as the point in a node when inserting / searching in a 2d-tree?** Go the right subtree as specified.

**Can I assume that all x- or y-coordinates of points inserted into the KdTree will be between 0 and 1?** Yes. You may also assume that the `insert()`, `contains()`, and `nearest()` methods in `KdTree` are passed points with x- and y-coordinates between 0 and 1. You may also assume that the `range()` method in `KdTree` is passed a rectangle that lies in the unit box.

**What should I do if a point is inserted twice in the data structure?** The data structure represents a set of points, so you should keep only one copy.

**How should I scale the coordinate system when drawing?** Don't, please keep the default range of 0 to 1.

**How should I set the size and color of the points and rectangles when drawing?** Use `StdDraw.setPenColor(StdDraw.BLACK)` and `StdDraw.setPenRadius(0.01)` before before drawing the points; use `StdDraw.setPenColor(StdDraw.RED)` or `StdDraw.setPenColor(StdDraw.BLUE)` and `StdDraw.setPenRadius()` before drawing the splitting lines.

**What should `range()` return if there are no points in the range?** It should return an `Iterable<Point2D>` object with zero points.

**How much memory does a `Point2D` object use?** For simplicity, assume that each `Point2D` object uses 32 bytes—in reality, it uses a bit more because of the `Comparator` instance variables.

**How much memory does a `RectHV` object use?** You can look at the code and analyze it.

**I run out of memory when running some of the large sample files. What should I do?** Be sure to ask Java for additional memory, e.g., `java -Xmx1600m RangeSearchVisualizer input1M.txt`.

## Testing

**Testing.** A good way to test `KdTree` is to perform the same sequence of operations on both the `PointSET` and `KdTree` data types and identify any discrepancies. The sample clients `RangeSearchVisualizer.java` and `NearestNeighborVisualizer.java` take this approach.

**Sample input files.** The zip file `kdtree.zip` contains many sample input files for testing.

- `circleN.txt` contains *n* points on the circumference of the circle centered on (0.5, 0.5) of radius 0.5.

The result of calling `draw()` on the points in `circle10.txt` should look like the following:

<svg viewBox="0 0 320 320" width="320" height="320" xmlns="http://www.w3.org/2000/svg" style="background:#ffffff; font-family:sans-serif; font-size:12px;">
  <!-- Unit square border -->
  <rect x="10" y="10" width="300" height="300" fill="none" stroke="#888888" stroke-width="1"/>

  <!-- Splitting lines (red = vertical, blue = horizontal) -->
  <!-- D: vertical x=0.794, y in [0, 1] -->
  <line x1="248.2" y1="10" x2="248.2" y2="310" stroke="#e53935" stroke-width="1"/>
  <!-- G: horizontal y=0.905, x in [0, 0.794] -->
  <line x1="10" y1="38.5" x2="248.2" y2="38.5" stroke="#1e88e5" stroke-width="1"/>
  <!-- J: vertical x=0.500, y in [0.905, 1] -->
  <line x1="160" y1="10" x2="160" y2="38.5" stroke="#e53935" stroke-width="1"/>
  <!-- A: vertical x=0.206, y in [0, 0.905] -->
  <line x1="71.8" y1="38.5" x2="71.8" y2="310" stroke="#e53935" stroke-width="1"/>
  <!-- C: horizontal y=0.345, x in [0, 0.206] -->
  <line x1="10" y1="206.5" x2="71.8" y2="206.5" stroke="#1e88e5" stroke-width="1"/>
  <!-- I: vertical x=0.024, y in [0.345, 0.905] -->
  <line x1="17.2" y1="38.5" x2="17.2" y2="206.5" stroke="#e53935" stroke-width="1"/>
  <!-- E: horizontal y=0.905, x in [0.794, 1] -->
  <line x1="248.2" y1="38.5" x2="310" y2="38.5" stroke="#1e88e5" stroke-width="1"/>
  <!-- B: horizontal y=0.655, x in [0.794, 1] -->
  <line x1="248.2" y1="113.5" x2="310" y2="113.5" stroke="#1e88e5" stroke-width="1"/>
  <!-- F: horizontal y=0.345, x in [0.794, 1] -->
  <line x1="248.2" y1="206.5" x2="310" y2="206.5" stroke="#1e88e5" stroke-width="1"/>

  <!-- Points A..J and query point p -->
  <circle cx="160" cy="10" r="2" fill="#000000"/>
  <text x="165" y="23" fill="#000000">J</text>

  <circle cx="248.2" cy="38.5" r="2" fill="#000000"/>
  <text x="255" y="52" fill="#000000">E</text>

  <circle cx="302.8" cy="113.5" r="2" fill="#000000"/>
  <text x="292" y="108" fill="#000000">B</text>

  <circle cx="302.8" cy="206.5" r="2" fill="#000000"/>
  <text x="292" y="201" fill="#000000">F</text>

  <circle cx="248.2" cy="281.5" r="2" fill="#000000"/>
  <text x="255" y="286" fill="#000000">D</text>

  <circle cx="160" cy="310" r="2" fill="#000000"/>
  <text x="155" y="302" fill="#000000">H</text>

  <circle cx="71.8" cy="281.5" r="2" fill="#000000"/>
  <text x="56" y="286" fill="#000000">A</text>

  <circle cx="17.2" cy="206.5" r="2" fill="#000000"/>
  <text x="15" y="222" fill="#000000">C</text>

  <circle cx="17.2" cy="113.5" r="2" fill="#000000"/>
  <text x="24" y="118" fill="#000000">I</text>

  <circle cx="71.8" cy="38.5" r="2" fill="#000000"/>
  <text x="55" y="53" fill="#000000">G</text>

  <circle cx="253" cy="220" r="2" fill="#000000"/>
  <text x="255" y="234" fill="#000000">p</text>
</svg>

<details>
<summary>Text fallback diagram (for plain-text Markdown renderers)</summary>

```text
  ┌───────────────────•J──────────────────┐
  │                  │(R)                 │
  ├──────•G──────────┴──────────┼•E───────┤  (B)
  │     │(R)                    │         │
  │(R)  │                       │         │
  │•I   │                       │       •B│
  │     │                       ├─────────┤  (B)
  │     │                       │(R)      │
  │     │                       │         │
  │•C───┼                       ├───────•F┤  (B)
  │(B)  │                       │ •p      │
  │     │                       │         │
  │   •A│                       │•D       │
  └─────┴────────────•H─────────┴─────────┘
  (R) = vertical red split, (B) = horizontal blue split
```

</details>

If `nearest()` is called with `p = (0.81, 0.30)` the number of nodes visited in order to find that `F` is nearest is 5.

Starting with `circle10000.txt` if `nearest()` is called with `p = (0.81, 0.30)` the number of nodes visited in order to find that `K` is nearest is 6.

## Possible Progress Steps

These are purely suggestions for how you might make progress. You do not have to follow these steps.

1. **Node data type.** There are several reasonable ways to represent a node in a 2d-tree. One approach is to include the point, a link to the left/bottom subtree, a link to the right/top subtree, and an axis-aligned rectangle corresponding to the node.

   ```java
   private static class Node {
       private Point2D p;      // the point
       private RectHV rect;    // the axis-aligned rectangle corresponding to this node
       private Node lb;        // the left/bottom subtree
       private Node rt;        // the right/top subtree
   }
   ```

   Unlike the `Node` class for BST, this `Node` class is static because it does not refer to a generic `Key` or `Value` type that depends on the object associated with the outer class. This saves the 8-byte inner class object overhead. (Making the `Node` class static in BST is also possible if you make the `Node` type itself generic as well). Also, since we don't need to implement the rank and select operations, there is no need to store the subtree size.

2. **Writing KdTree.** Start by writing `isEmpty()` and `size()`. These should be very easy. From there, write a simplified version of `insert()` which does everything except set up the `RectHV` for each node. Write the `contains()` method, and use this to test that `insert()` was implemented properly. Note that `insert()` and `contains()` are best implemented by using private helper methods analogous to those found on page 399 of the book or by looking at `BST.java`. We recommend using orientation as an argument to these helper methods.

   Now add the code to `insert()` which sets up the `RectHV` for each `Node`. Next, write `draw()`, and use this to test these rectangles. Finish up `KdTree` with the `nearest` and `range` methods. Finally, test your implementation using our interactive client programs as well as any other tests you'd like to conduct.

## Optimizations

These are many ways to improve performance of your 2d-tree. Here are some ideas.

- **Squared distances.** Whenever you need to compare two Euclidean distances, it is often more efficient to compare the squares of the two distances to avoid the expensive operation of taking square roots. Everyone should implement this optimization because it is both easy to do and likely a bottleneck.
- **Range search.** Instead of checking whether the query rectangle intersects the rectangle corresponding to a node, it suffices to check only whether the query rectangle intersects the splitting line segment: if it does, then recursively search both subtrees; otherwise, recursively search the one subtree where points intersecting the query rectangle could be.
- **Save memory.** You are not required to explicitly store a `RectHV` in each 2d-tree node (though it is probably wise in your first version).

---
Citations

  1. https://coursera.cs.princeton.edu/algs4/assignments/kdtree/faq.php
  2. https://github.com/powerlim2/coursera
  3. https://www.cs.princeton.edu/courses/archive/fall11/cos226/checklist/kdtree.html
  4. https://github.com/Ramin8or/algorithms
  5. https://www.cs.princeton.edu/courses/archive/spring12/cos226/checklist/kdtree.html

---
<p><sub><em>2026, Corto Inc</sub></em></p>
