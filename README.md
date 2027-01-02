<a name="dsa-top"></a>

<p align="center">
  <a href="#dsa-why">Why this repo</a> · <a href="#dsa-roadmap">Roadmap</a> · <a href="#dsa-patterns">Patterns</a> · <a href="#dsa-plan">Plan</a> · <a href="#dsa-use">How to use</a><br>
  <a href="#dsa-index">Problem index</a> · <a href="#dsa-files">Folders</a> · <a href="#dsa-contribute">Contribute</a> · <a href="#dsa-history">Star history</a>
</p>

<h1 align="center"><picture><source media="(max-width: 600px)" srcset="./assets/readme/hero-mobile.svg"><img src="./assets/readme/hero.svg" width="100%" alt="Complete DSA Preparation — LeetCode interview practice in Java and Python."></picture></h1>

<p align="center"><strong>Learn to choose an algorithm, defend its cost, and solve a variation without hints.</strong></p>

<p align="center"><a href="https://github.com/Abhishek7439/Complete-DSA-Preparation/stargazers"><img src="https://img.shields.io/github/stars/Abhishek7439/Complete-DSA-Preparation?style=flat-square&amp;labelColor=172339&amp;color=FFBE49&amp;label=Stars" alt="GitHub stars"></a> <a href="https://github.com/Abhishek7439/Complete-DSA-Preparation/forks"><img src="https://img.shields.io/github/forks/Abhishek7439/Complete-DSA-Preparation?style=flat-square&amp;labelColor=172339&amp;color=FFBE49&amp;label=Forks" alt="GitHub forks"></a> <a href="#dsa-roadmap"><img src="https://img.shields.io/badge/Problems-122-FFBE49?style=flat-square&amp;labelColor=172339" alt="122 problems"></a> <a href="https://github.com/Abhishek7439/Complete-DSA-Preparation/pulls"><img src="https://img.shields.io/github/issues-pr/Abhishek7439/Complete-DSA-Preparation?style=flat-square&amp;labelColor=172339&amp;color=FFBE49&amp;label=Open%20PRs" alt="Open pull requests"></a></p>

<p align="center"><a href="#dsa-patterns"><picture><source media="(max-width: 600px)" srcset="./assets/readme/pattern-wall-mobile.svg"><img src="./assets/readme/pattern-wall.svg" width="100%" alt="Six practice cues for hash sets, binary search, linked lists, graph search, sliding windows, and dynamic programming. Open the pattern guide."></picture></a></p>

<a name="dsa-why"></a>

<h2 align="center"><picture><source media="(max-width: 600px)" srcset="./assets/readme/why-mobile.svg"><img src="./assets/readme/why.svg" width="100%" alt="Why this repo — Practice the decisions behind the code."></picture></h2>

- **Start with the question.** Each of the 122 folders pairs a statement with a submission. Solve it first, then compare your code with the submission. The archive has 121 Java solutions and one in [Python](https://github.com/Abhishek7439/Complete-DSA-Preparation/blob/main/3842-toggle-light-bulbs/3842-toggle-light-bulbs.py).
- **Change one constraint.** Compare [distinct values](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0153-find-minimum-in-rotated-sorted-array) with [duplicates](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0154-find-minimum-in-rotated-sorted-array-ii). Find the exact line where the binary search has to change.
- **Pick a gap in your practice.** The [roadmap](#dsa-roadmap) breaks down 54 topic tags by difficulty. The [pattern guide](#dsa-patterns) connects each technique to a problem you can open.
- **Test recall.** Each week in the [study plan](#dsa-plan) ends with a decision to explain out loud. The [revision schedule](#dsa-use) brings you back to the same problem with fewer cues.

<p align="center"><a href="https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3842-toggle-light-bulbs"><picture><source media="(max-width: 600px)" srcset="./assets/readme/toggle-bulbs-mobile.svg"><img src="./assets/readme/toggle-bulbs.svg" width="100%" alt="Toggle Light Bulbs. Toggling 3, 5, then 3 leaves only bulb 5 on."></picture></a></p>

**[Toggle Light Bulbs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3842-toggle-light-bulbs)** · Start with an empty set. Add a bulb when it turns on and remove it when it turns off. After `[3, 5, 3]`, the set contains only `5`. The [Python submission](https://github.com/Abhishek7439/Complete-DSA-Preparation/blob/main/3842-toggle-light-bulbs/3842-toggle-light-bulbs.py) sorts the remaining IDs before returning them.

<p align="center"><a href="https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0061-rotate-list"><picture><source media="(max-width: 600px)" srcset="./assets/readme/rotate-list-mobile.svg"><img src="./assets/readme/rotate-list.svg" width="100%" alt="Rotate List. Moving the final two nodes of 1, 2, 3, 4, 5 to the front gives 4, 5, 1, 2, 3."></picture></a></p>

**[Rotate List](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0061-rotate-list)** · Join the tail to the head. For five nodes and two right shifts, node 3 becomes the new tail. Save node 4 as the new head before you break the ring. Try the [Java solution](https://github.com/Abhishek7439/Complete-DSA-Preparation/blob/main/0061-rotate-list/0061-rotate-list.java) with seven shifts. Why is the result the same?

<p align="center"><a href="https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0153-find-minimum-in-rotated-sorted-array"><picture><source media="(max-width: 600px)" srcset="./assets/readme/binary-search-mobile.svg"><img src="./assets/readme/binary-search.svg" width="100%" alt="Find the minimum of [3, 4, 5, 1, 2]. Discard 3, 4, and 5. The remaining minimum is 1."></picture></a></p>

**[Find Minimum in Rotated Sorted Array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0153-find-minimum-in-rotated-sorted-array)** · Compare the middle value, 5, with the last value, 2. The rotation point must lie to the right of 5. The [Java submission](https://github.com/Abhishek7439/Complete-DSA-Preparation/blob/main/0153-find-minimum-in-rotated-sorted-array/0153-find-minimum-in-rotated-sorted-array.java) keeps the last value as a fixed reference.

<a name="dsa-roadmap"></a>

<h2 align="center"><picture><source media="(max-width: 600px)" srcset="./assets/readme/roadmap-mobile.svg"><img src="./assets/readme/roadmap.svg" width="100%" alt="Topic roadmap — Find a problem by difficulty."></picture></h2>

**122 distinct problems** · 30 easy · 69 medium · 23 hard. The [source snapshot](https://github.com/Abhishek7439/Complete-DSA-Preparation/commit/b47fc46c8ff13fd02b81ed5db4e3ece5dc6679da) has 120 tagged problems. Each row counts a tag once per problem, so the rows overlap. Status shows which difficulty levels are available for that tag.

| Topic | Total | Easy | Medium | Hard | Status |
| :--- | ---: | ---: | ---: | ---: | :--- |
| Array | 86 | 17 | 51 | 18 | All levels |
| String | 27 | 10 | 13 | 4 | All levels |
| Hash Table | 22 | 4 | 14 | 4 | All levels |
| Two Pointers | 13 | 6 | 6 | 1 | All levels |
| Sliding Window | 6 | 2 | 2 | 2 | All levels |
| Binary Search | 12 | 3 | 5 | 4 | All levels |
| Linked List | 2 | 0 | 2 | 0 | Medium only |
| Tree | 5 | 0 | 3 | 2 | No easy |
| Graph Theory | 4 | 0 | 1 | 3 | No easy |
| Greedy | 14 | 3 | 9 | 2 | All levels |
| Backtracking | 1 | 0 | 1 | 0 | Medium only |
| Dynamic Programming | 23 | 0 | 15 | 8 | No easy |

<details>
<summary><strong>Show the other 42 topics</strong> · alphabetical order</summary>

| Topic | Total | Easy | Medium | Hard | Status |
| :--- | ---: | ---: | ---: | ---: | :--- |
| Binary Indexed Tree | 2 | 0 | 0 | 2 | Hard only |
| Binary Tree | 1 | 0 | 1 | 0 | Medium only |
| Bit Manipulation | 5 | 0 | 3 | 2 | No easy |
| Breadth-First Search | 10 | 0 | 8 | 2 | No easy |
| Combinatorics | 1 | 0 | 1 | 0 | Medium only |
| Counting | 3 | 2 | 1 | 0 | No hard |
| Data Stream | 1 | 0 | 1 | 0 | Medium only |
| Depth-First Search | 14 | 0 | 10 | 4 | No easy |
| Design | 2 | 0 | 2 | 0 | Medium only |
| Directed Acyclic Graph | 1 | 0 | 0 | 1 | Hard only |
| Divide and Conquer | 1 | 0 | 0 | 1 | Hard only |
| Enumeration | 2 | 1 | 1 | 0 | No hard |
| Euclidean Algorithm | 1 | 0 | 1 | 0 | Medium only |
| Eulerian Circuit | 1 | 0 | 0 | 1 | Hard only |
| Eulerian Path | 1 | 0 | 0 | 1 | Hard only |
| Geometry | 1 | 0 | 0 | 1 | Hard only |
| Greatest Common Divisor | 1 | 0 | 1 | 0 | Medium only |
| Hash Function | 1 | 0 | 0 | 1 | Hard only |
| Heap (Priority Queue) | 6 | 0 | 3 | 3 | No easy |
| Inclusion-Exclusion Principle | 1 | 0 | 1 | 0 | Medium only |
| Least Common Multiple | 1 | 0 | 1 | 0 | Medium only |
| Math | 28 | 7 | 16 | 5 | All levels |
| Matrix | 16 | 1 | 14 | 1 | All levels |
| Monotonic Queue | 1 | 0 | 0 | 1 | Hard only |
| Monotonic Stack | 1 | 0 | 0 | 1 | Hard only |
| Number Theory | 3 | 1 | 2 | 0 | No hard |
| Ordered Set | 2 | 0 | 0 | 2 | Hard only |
| Prefix Sum | 10 | 2 | 7 | 1 | All levels |
| Queue | 1 | 0 | 0 | 1 | Hard only |
| Recursion | 1 | 0 | 1 | 0 | Medium only |
| Rolling Hash | 1 | 0 | 0 | 1 | Hard only |
| Segment Tree | 4 | 0 | 0 | 4 | Hard only |
| Semi-Eulerian Graph | 1 | 0 | 0 | 1 | Hard only |
| Shortest Path | 1 | 0 | 1 | 0 | Medium only |
| Simulation | 10 | 5 | 4 | 1 | All levels |
| Sorting | 19 | 5 | 10 | 4 | All levels |
| Stack | 2 | 0 | 1 | 1 | No easy |
| String Matching | 2 | 1 | 0 | 1 | No medium |
| Suffix Array | 1 | 0 | 0 | 1 | Hard only |
| Topological Sort | 1 | 0 | 0 | 1 | Hard only |
| Trie | 3 | 0 | 2 | 1 | No easy |
| Union-Find | 8 | 0 | 7 | 1 | No easy |

</details>

<a name="dsa-patterns"></a>

<h2 align="center"><picture><source media="(max-width: 600px)" srcset="./assets/readme/patterns-mobile.svg"><img src="./assets/readme/patterns.svg" width="100%" alt="Recognize 14 core DSA patterns."></picture></h2>

Read the clue first. Name the information your solution must keep, then open the exercise.

| Pattern | Clue in the problem | Practice |
| :--- | :--- | :--- |
| **1. Hash set** | A repeated event changes membership. | [Toggle Light Bulbs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3842-toggle-light-bulbs) |
| **2. Prefix sums** | Many ranges share the same partial sums. | [Left and Right Sum Differences](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2574-left-and-right-sum-differences) |
| **3. Two pointers** | Both inputs are ordered. A failed comparison rules out a value. | [Maximum Distance Between a Pair of Values](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1855-maximum-distance-between-a-pair-of-values) |
| **4. Sliding window** | Requests enter and expire as the query time advances. | [Count Zero Request Servers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2747-count-zero-request-servers) |
| **5. Interval intersection** | You need the dates shared by two ranges. | [Count Days Spent Together](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2409-count-days-spent-together) |
| **6. Binary search** | A comparison rules out a contiguous range of candidates. | [Find Minimum in Rotated Sorted Array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0153-find-minimum-in-rotated-sorted-array) |
| **7. Linked-list rewiring** | The order changes while the nodes stay the same. | [Rotate List](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0061-rotate-list) |
| **8. Stack** | Removing a pair can expose another pair immediately. | [Resulting String After Adjacent Removals](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3561-resulting-string-after-adjacent-removals) |
| **9. Breadth-first search** | Every move costs one step. Find the fewest moves. | [Jump Game IV](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1345-jump-game-iv) |
| **10. Depth-first search** | A connected region must satisfy a boundary condition. | [Number of Closed Islands](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1254-number-of-closed-islands) |
| **11. Priority queues** | The next job depends on availability, weight and index. | [Process Tasks Using Servers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1882-process-tasks-using-servers) |
| **12. Backtracking** | A partial answer already violates a rule. | [Happy Strings of Length n](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1415-the-k-th-lexicographical-string-of-all-happy-strings-of-length-n) |
| **13. Greedy choice** | Every third candy is free if it costs no more than either paid candy. | [Buying Candies With Discount](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2144-minimum-cost-of-buying-candies-with-discount) |
| **14. Dynamic programming** | Different paths reach the same cell with different products. | [Maximum Non-Negative Product in a Matrix](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1594-maximum-non-negative-product-in-a-matrix) |

### What changes when values repeat?

<p align="center"><picture><source media="(max-width: 600px)" srcset="./assets/readme/compare-mobile.svg"><img src="./assets/readme/compare.svg" width="100%" alt="Distinct values can eliminate half the range. If the midpoint and right endpoint tie, drop the duplicate endpoint."></picture></p>

In [the distinct version](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0153-find-minimum-in-rotated-sorted-array), a comparison can remove half the search interval. In [the version with duplicates](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0154-find-minimum-in-rotated-sorted-array-ii), the middle and right values of `[1, 0, 1, 1, 1]` are both 1. Moving the left boundary past the midpoint would discard 0. The [second solution](https://github.com/Abhishek7439/Complete-DSA-Preparation/blob/main/0154-find-minimum-in-rotated-sorted-array-ii/0154-find-minimum-in-rotated-sorted-array-ii.java) decrements the right boundary by one. A long run of equal values can turn `O(log n)` into `O(n)`.

<a name="dsa-plan"></a>

<h2 align="center"><picture><source media="(max-width: 600px)" srcset="./assets/readme/plan-mobile.svg"><img src="./assets/readme/plan.svg" width="100%" alt="Eight-week study plan."></picture></h2>

Use these problems as weekly starting points. If you already know one, choose another from the [index](#dsa-index). Finish each week by answering the checkpoint without opening a solution.

| Week | Focus | Practice | Checkpoint |
| ---: | :--- | :--- | :--- |
| 1 | Arrays and sets | [Sum Differences](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2574-left-and-right-sum-differences) · [Toggle Light Bulbs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3842-toggle-light-bulbs) | Name what the running sum or set holds after each update. |
| 2 | Pointers and ranges | [Pair Distance](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1855-maximum-distance-between-a-pair-of-values) · [Shared Dates](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2409-count-days-spent-together) · [Server Logs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2747-count-zero-request-servers) | Show which elements leave the range and why. |
| 3 | Binary search | [Distinct Values](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0153-find-minimum-in-rotated-sorted-array) · [Duplicates](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0154-find-minimum-in-rotated-sorted-array-ii) · [Target Search](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0033-search-in-rotated-sorted-array) | Explain why equal endpoints can make the worst case linear. |
| 4 | Lists and stacks | [Rotate List](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0061-rotate-list) · [Adjacent Removals](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3561-resulting-string-after-adjacent-removals) | Draw the links or the stack after each change. |
| 5 | Trees and graphs | [Build a Tree](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2196-create-binary-tree-from-descriptions) · [Jump Game III](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1306-jump-game-iii) · [Closed Islands](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1254-number-of-closed-islands) | Define a neighbor and decide when to mark it visited. |
| 6 | Heaps and greedy choices | [Assign Servers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1882-process-tasks-using-servers) · [Candy Discounts](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2144-minimum-cost-of-buying-candies-with-discount) | Explain a tie-break and justify a greedy choice. |
| 7 | Backtracking and DP | [Happy Strings](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1415-the-k-th-lexicographical-string-of-all-happy-strings-of-length-n) · [Grid Products](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1594-maximum-non-negative-product-in-a-matrix) · [Jump Game V](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1340-jump-game-v) | Name the state. Show which choices share it. |
| 8 | Mock interviews | [Smallest String With Swaps](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1202-smallest-string-with-swaps) · [Jump Game IV](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1345-jump-game-iv) | Solve one unseen problem in 45 minutes. Retry the part that needed a hint. |

<a name="dsa-use"></a>

<h2 align="center"><picture><source media="(max-width: 600px)" srcset="./assets/readme/use-mobile.svg"><img src="./assets/readme/use.svg" width="100%" alt="How to use this repo — Solve it again from memory."></picture></h2>

1. **Predict.** Read the problem’s README. Write down the constraints, a small input, and the output you expect.
2. **Solve.** Work from a blank file. Start with a simple approach. Name the repeated work, then explain what your faster approach keeps true.
3. **Compare.** Open the submission. Test a normal case and a boundary case. Record the time cost, extra space, and the first decision you would change.
4. **Revisit.** Try again without notes on days **1, 3, 7, and 14**. First repeat the solve, then trace a boundary case, change one constraint, and finally explain the approach out loud.

<p align="center"><picture><source media="(max-width: 600px)" srcset="./assets/readme/revision-mobile.svg"><img src="./assets/readme/revision.svg" width="100%" alt="Solve on day 0. Retry on day 1, trace on day 3, adapt on day 7, and explain on day 14."></picture></p>

<details>
<summary><strong>Copy a one-problem revision note</strong></summary>

```text
Problem and date
Clue I missed
What stays true after each step
Time and extra space
Boundary case and expected result
Next attempt without notes
```

</details>

<a name="dsa-index"></a>

## Problem index

Two folders sit outside the generated topic list. Start with [Minimum Operations to Sort a Permutation](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3942-minimum-operations-to-sort-a-permutation) or [Create Grid With Exactly One Path](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3963-create-grid-with-exactly-one-path).

<details>
<summary><strong>Browse all 54 LeetCode topic tags</strong> · 120 distinct problems</summary>

<!---LeetCode Topics Start-->
# LeetCode Topics
## Array
|  |
| ------- |
| [0033-search-in-rotated-sorted-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0033-search-in-rotated-sorted-array) |
| [0048-rotate-image](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0048-rotate-image) |
| [0153-find-minimum-in-rotated-sorted-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0153-find-minimum-in-rotated-sorted-array) |
| [0154-find-minimum-in-rotated-sorted-array-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0154-find-minimum-in-rotated-sorted-array-ii) |
| [0396-rotate-function](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0396-rotate-function) |
| [0453-minimum-moves-to-equal-array-elements](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0453-minimum-moves-to-equal-array-elements) |
| [0462-minimum-moves-to-equal-array-elements-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0462-minimum-moves-to-equal-array-elements-ii) |
| [1202-smallest-string-with-swaps](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1202-smallest-string-with-swaps) |
| [1254-number-of-closed-islands](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1254-number-of-closed-islands) |
| [1267-count-servers-that-communicate](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1267-count-servers-that-communicate) |
| [1306-jump-game-iii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1306-jump-game-iii) |
| [1340-jump-game-v](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1340-jump-game-v) |
| [1345-jump-game-iv](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1345-jump-game-iv) |
| [1352-product-of-the-last-k-numbers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1352-product-of-the-last-k-numbers) |
| [1357-apply-discount-every-n-orders](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1357-apply-discount-every-n-orders) |
| [1385-find-the-distance-value-between-two-arrays](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1385-find-the-distance-value-between-two-arrays) |
| [1391-check-if-there-is-a-valid-path-in-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1391-check-if-there-is-a-valid-path-in-a-grid) |
| [1524-number-of-sub-arrays-with-odd-sum](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1524-number-of-sub-arrays-with-odd-sum) |
| [1559-detect-cycles-in-2d-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1559-detect-cycles-in-2d-grid) |
| [1594-maximum-non-negative-product-in-a-matrix](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1594-maximum-non-negative-product-in-a-matrix) |
| [1606-find-servers-that-handled-most-number-of-requests](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1606-find-servers-that-handled-most-number-of-requests) |
| [1665-minimum-initial-energy-to-finish-tasks](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1665-minimum-initial-energy-to-finish-tasks) |
| [1674-minimum-moves-to-make-array-complementary](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1674-minimum-moves-to-make-array-complementary) |
| [1722-minimize-hamming-distance-after-swap-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1722-minimize-hamming-distance-after-swap-operations) |
| [1752-check-if-array-is-sorted-and-rotated](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1752-check-if-array-is-sorted-and-rotated) |
| [1855-maximum-distance-between-a-pair-of-values](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1855-maximum-distance-between-a-pair-of-values) |
| [1861-rotating-the-box](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1861-rotating-the-box) |
| [1882-process-tasks-using-servers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1882-process-tasks-using-servers) |
| [1914-cyclically-rotating-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1914-cyclically-rotating-a-grid) |
| [1961-check-if-string-is-a-prefix-of-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/1961-check-if-string-is-a-prefix-of-array) |
| [1992-find-all-groups-of-farmland](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/1992-find-all-groups-of-farmland) |
| [2033-minimum-operations-to-make-a-uni-value-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2033-minimum-operations-to-make-a-uni-value-grid) |
| [2053-kth-distinct-string-in-an-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2053-kth-distinct-string-in-an-array) |
| [2088-count-fertile-pyramids-in-a-land](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2088-count-fertile-pyramids-in-a-land) |
| [2097-valid-arrangement-of-pairs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2097-valid-arrangement-of-pairs) |
| [2104-sum-of-subarray-ranges](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2104-sum-of-subarray-ranges) |
| [2126-destroying-asteroids](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2126-destroying-asteroids) |
| [2144-minimum-cost-of-buying-candies-with-discount](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2144-minimum-cost-of-buying-candies-with-discount) |
| [2161-partition-array-according-to-given-pivot](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2161-partition-array-according-to-given-pivot) |
| [2196-create-binary-tree-from-descriptions](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2196-create-binary-tree-from-descriptions) |
| [2256-minimum-average-difference](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2256-minimum-average-difference) |
| [2295-replace-elements-in-an-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2295-replace-elements-in-an-array) |
| [2301-match-substring-after-replacement](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2301-match-substring-after-replacement) |
| [2452-words-within-two-edits-of-dictionary](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2452-words-within-two-edits-of-dictionary) |
| [2540-minimum-common-value](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2540-minimum-common-value) |
| [2553-separate-the-digits-in-an-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2553-separate-the-digits-in-an-array) |
| [2567-minimum-score-by-changing-two-elements](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2567-minimum-score-by-changing-two-elements) |
| [2574-left-and-right-sum-differences](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2574-left-and-right-sum-differences) |
| [2615-sum-of-distances](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2615-sum-of-distances) |
| [2657-find-the-prefix-common-array-of-two-arrays](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2657-find-the-prefix-common-array-of-two-arrays) |
| [2747-count-zero-request-servers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2747-count-zero-request-servers) |
| [2770-maximum-number-of-jumps-to-reach-the-last-index](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2770-maximum-number-of-jumps-to-reach-the-last-index) |
| [2784-check-if-array-is-good](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2784-check-if-array-is-good) |
| [3041-maximize-consecutive-elements-in-an-array-after-modification](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3041-maximize-consecutive-elements-in-an-array-after-modification) |
| [3043-find-the-length-of-the-longest-common-prefix](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3043-find-the-length-of-the-longest-common-prefix) |
| [3093-longest-common-suffix-queries](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3093-longest-common-suffix-queries) |
| [3105-longest-strictly-increasing-or-strictly-decreasing-subarray](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3105-longest-strictly-increasing-or-strictly-decreasing-subarray) |
| [3161-block-placement-queries](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3161-block-placement-queries) |
| [3225-maximum-score-from-grid-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3225-maximum-score-from-grid-operations) |
| [3300-minimum-element-after-replacement-with-digit-sum](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3300-minimum-element-after-replacement-with-digit-sum) |
| [3331-find-subtree-sizes-after-changes](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3331-find-subtree-sizes-after-changes) |
| [3364-minimum-positive-sum-subarray](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3364-minimum-positive-sum-subarray) |
| [3411-maximum-subarray-with-equal-products](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3411-maximum-subarray-with-equal-products) |
| [3420-count-non-decreasing-subarrays-after-k-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3420-count-non-decreasing-subarrays-after-k-operations) |
| [3464-maximize-the-distance-between-points-on-a-square](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3464-maximize-the-distance-between-points-on-a-square) |
| [3500-minimum-cost-to-divide-array-into-subarrays](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3500-minimum-cost-to-divide-array-into-subarrays) |
| [3505-minimum-operations-to-make-elements-within-k-subarrays-equal](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3505-minimum-operations-to-make-elements-within-k-subarrays-equal) |
| [3530-maximum-profit-from-valid-topological-order-in-dag](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3530-maximum-profit-from-valid-topological-order-in-dag) |
| [3559-number-of-ways-to-assign-edge-weights-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3559-number-of-ways-to-assign-edge-weights-ii) |
| [3567-minimum-absolute-difference-in-sliding-submatrix](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3567-minimum-absolute-difference-in-sliding-submatrix) |
| [3619-count-islands-with-total-value-divisible-by-k](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3619-count-islands-with-total-value-divisible-by-k) |
| [3629-minimum-jumps-to-reach-end-via-prime-teleportation](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3629-minimum-jumps-to-reach-end-via-prime-teleportation) |
| [3633-earliest-finish-time-for-land-and-water-rides-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3633-earliest-finish-time-for-land-and-water-rides-i) |
| [3635-earliest-finish-time-for-land-and-water-rides-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3635-earliest-finish-time-for-land-and-water-rides-ii) |
| [3643-flip-square-submatrix-vertically](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3643-flip-square-submatrix-vertically) |
| [3644-maximum-k-to-sort-a-permutation](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3644-maximum-k-to-sort-a-permutation) |
| [3660-jump-game-ix](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3660-jump-game-ix) |
| [3665-twisted-mirror-path-count](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3665-twisted-mirror-path-count) |
| [3689-maximum-total-subarray-value-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3689-maximum-total-subarray-value-i) |
| [3691-maximum-total-subarray-value-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3691-maximum-total-subarray-value-ii) |
| [3693-climbing-stairs-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3693-climbing-stairs-ii) |
| [3732-maximum-product-of-three-elements-after-one-replacement](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3732-maximum-product-of-three-elements-after-one-replacement) |
| [3736-minimum-moves-to-equal-array-elements-iii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3736-minimum-moves-to-equal-array-elements-iii) |
| [3738-longest-non-decreasing-subarray-after-replacing-at-most-one-element](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3738-longest-non-decreasing-subarray-after-replacing-at-most-one-element) |
| [3742-maximum-path-score-in-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3742-maximum-path-score-in-a-grid) |
| [3761-minimum-absolute-distance-between-mirror-pairs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3761-minimum-absolute-distance-between-mirror-pairs) |
| [3838-weighted-word-mapping](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3838-weighted-word-mapping) |
| [3841-palindromic-path-queries-in-a-tree](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3841-palindromic-path-queries-in-a-tree) |
| [3842-toggle-light-bulbs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3842-toggle-light-bulbs) |
| [3872-longest-arithmetic-sequence-after-changing-at-most-one-element](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3872-longest-arithmetic-sequence-after-changing-at-most-one-element) |
| [3882-minimum-xor-path-in-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3882-minimum-xor-path-in-a-grid) |
| [3934-smallest-unique-subarray](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3934-smallest-unique-subarray) |
| [3940-limit-occurrences-in-sorted-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3940-limit-occurrences-in-sorted-array) |
| [3946-maximum-number-of-items-from-sale-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3946-maximum-number-of-items-from-sale-i) |
| [3947-maximum-number-of-items-from-sale-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3947-maximum-number-of-items-from-sale-ii) |
| [3964-minimum-lights-to-illuminate-a-road](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3964-minimum-lights-to-illuminate-a-road) |
## Bit Manipulation
|  |
| ------- |
| [0672-bulb-switcher-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/0672-bulb-switcher-ii) |
| [2657-find-the-prefix-common-array-of-two-arrays](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2657-find-the-prefix-common-array-of-two-arrays) |
| [3530-maximum-profit-from-valid-topological-order-in-dag](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3530-maximum-profit-from-valid-topological-order-in-dag) |
| [3559-number-of-ways-to-assign-edge-weights-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3559-number-of-ways-to-assign-edge-weights-ii) |
| [3644-maximum-k-to-sort-a-permutation](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3644-maximum-k-to-sort-a-permutation) |
| [3841-palindromic-path-queries-in-a-tree](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3841-palindromic-path-queries-in-a-tree) |
| [3882-minimum-xor-path-in-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3882-minimum-xor-path-in-a-grid) |
## Math
|  |
| ------- |
| [0002-add-two-numbers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0002-add-two-numbers) |
| [0009-palindrome-number](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0009-palindrome-number) |
| [0048-rotate-image](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0048-rotate-image) |
| [0319-bulb-switcher](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/0319-bulb-switcher) |
| [0396-rotate-function](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0396-rotate-function) |
| [0453-minimum-moves-to-equal-array-elements](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0453-minimum-moves-to-equal-array-elements) |
| [0462-minimum-moves-to-equal-array-elements-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0462-minimum-moves-to-equal-array-elements-ii) |
| [0672-bulb-switcher-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/0672-bulb-switcher-ii) |
| [0788-rotated-digits](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0788-rotated-digits) |
| [1201-ugly-number-iii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1201-ugly-number-iii) |
| [1352-product-of-the-last-k-numbers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1352-product-of-the-last-k-numbers) |
| [1524-number-of-sub-arrays-with-odd-sum](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1524-number-of-sub-arrays-with-odd-sum) |
| [2033-minimum-operations-to-make-a-uni-value-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2033-minimum-operations-to-make-a-uni-value-grid) |
| [2409-count-days-spent-together](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2409-count-days-spent-together) |
| [3300-minimum-element-after-replacement-with-digit-sum](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3300-minimum-element-after-replacement-with-digit-sum) |
| [3360-stone-removal-game](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3360-stone-removal-game) |
| [3411-maximum-subarray-with-equal-products](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3411-maximum-subarray-with-equal-products) |
| [3464-maximize-the-distance-between-points-on-a-square](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3464-maximize-the-distance-between-points-on-a-square) |
| [3505-minimum-operations-to-make-elements-within-k-subarrays-equal](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3505-minimum-operations-to-make-elements-within-k-subarrays-equal) |
| [3558-number-of-ways-to-assign-edge-weights-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3558-number-of-ways-to-assign-edge-weights-i) |
| [3559-number-of-ways-to-assign-edge-weights-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3559-number-of-ways-to-assign-edge-weights-ii) |
| [3629-minimum-jumps-to-reach-end-via-prime-teleportation](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3629-minimum-jumps-to-reach-end-via-prime-teleportation) |
| [3700-number-of-zigzag-arrays-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3700-number-of-zigzag-arrays-ii) |
| [3732-maximum-product-of-three-elements-after-one-replacement](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3732-maximum-product-of-three-elements-after-one-replacement) |
| [3736-minimum-moves-to-equal-array-elements-iii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3736-minimum-moves-to-equal-array-elements-iii) |
| [3751-total-waviness-of-numbers-in-range-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3751-total-waviness-of-numbers-in-range-i) |
| [3753-total-waviness-of-numbers-in-range-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3753-total-waviness-of-numbers-in-range-ii) |
| [3761-minimum-absolute-distance-between-mirror-pairs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3761-minimum-absolute-distance-between-mirror-pairs) |
| [3783-mirror-distance-of-an-integer](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3783-mirror-distance-of-an-integer) |
| [3789-minimum-cost-to-acquire-required-items](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3789-minimum-cost-to-acquire-required-items) |
| [3894-traffic-signal-color](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3894-traffic-signal-color) |
## String
|  |
| ------- |
| [0796-rotate-string](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0796-rotate-string) |
| [1202-smallest-string-with-swaps](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1202-smallest-string-with-swaps) |
| [1221-split-a-string-in-balanced-strings](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1221-split-a-string-in-balanced-strings) |
| [1415-the-k-th-lexicographical-string-of-all-happy-strings-of-length-n](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1415-the-k-th-lexicographical-string-of-all-happy-strings-of-length-n) |
| [1784-check-if-binary-string-has-at-most-one-segment-of-ones](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1784-check-if-binary-string-has-at-most-one-segment-of-ones) |
| [1796-second-largest-digit-in-a-string](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/1796-second-largest-digit-in-a-string) |
| [1844-replace-all-digits-with-characters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/1844-replace-all-digits-with-characters) |
| [1871-jump-game-vii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1871-jump-game-vii) |
| [1961-check-if-string-is-a-prefix-of-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/1961-check-if-string-is-a-prefix-of-array) |
| [2053-kth-distinct-string-in-an-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2053-kth-distinct-string-in-an-array) |
| [2060-check-if-an-original-string-exists-given-two-encoded-strings](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2060-check-if-an-original-string-exists-given-two-encoded-strings) |
| [2086-minimum-number-of-food-buckets-to-feed-the-hamsters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2086-minimum-number-of-food-buckets-to-feed-the-hamsters) |
| [2124-check-if-all-as-appears-before-all-bs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2124-check-if-all-as-appears-before-all-bs) |
| [2243-calculate-digit-sum-of-a-string](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2243-calculate-digit-sum-of-a-string) |
| [2262-total-appeal-of-a-string](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2262-total-appeal-of-a-string) |
| [2301-match-substring-after-replacement](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2301-match-substring-after-replacement) |
| [2409-count-days-spent-together](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2409-count-days-spent-together) |
| [2452-words-within-two-edits-of-dictionary](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2452-words-within-two-edits-of-dictionary) |
| [2833-furthest-point-from-origin](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2833-furthest-point-from-origin) |
| [2911-minimum-changes-to-make-k-semi-palindromes](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2911-minimum-changes-to-make-k-semi-palindromes) |
| [2914-minimum-number-of-changes-to-make-binary-string-beautiful](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2914-minimum-number-of-changes-to-make-binary-string-beautiful) |
| [3043-find-the-length-of-the-longest-common-prefix](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3043-find-the-length-of-the-longest-common-prefix) |
| [3093-longest-common-suffix-queries](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3093-longest-common-suffix-queries) |
| [3120-count-the-number-of-special-characters-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3120-count-the-number-of-special-characters-i) |
| [3121-count-the-number-of-special-characters-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3121-count-the-number-of-special-characters-ii) |
| [3331-find-subtree-sizes-after-changes](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3331-find-subtree-sizes-after-changes) |
| [3545-minimum-deletions-for-at-most-k-distinct-characters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3545-minimum-deletions-for-at-most-k-distinct-characters) |
| [3561-resulting-string-after-adjacent-removals](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3561-resulting-string-after-adjacent-removals) |
| [3838-weighted-word-mapping](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3838-weighted-word-mapping) |
| [3841-palindromic-path-queries-in-a-tree](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3841-palindromic-path-queries-in-a-tree) |
| [3884-first-matching-character-from-both-ends](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3884-first-matching-character-from-both-ends) |
| [3894-traffic-signal-color](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3894-traffic-signal-color) |
| [3941-password-strength](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3941-password-strength) |
| [3970-shortest-path-with-at-most-k-consecutive-identical-characters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3970-shortest-path-with-at-most-k-consecutive-identical-characters) |
| [3983-subsequence-after-one-replacement](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3983-subsequence-after-one-replacement) |
## Depth-First Search
|  |
| ------- |
| [0672-bulb-switcher-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/0672-bulb-switcher-ii) |
| [1202-smallest-string-with-swaps](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1202-smallest-string-with-swaps) |
| [1203-sort-items-by-groups-respecting-dependencies](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1203-sort-items-by-groups-respecting-dependencies) |
| [1254-number-of-closed-islands](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1254-number-of-closed-islands) |
| [1267-count-servers-that-communicate](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1267-count-servers-that-communicate) |
| [1306-jump-game-iii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1306-jump-game-iii) |
| [1391-check-if-there-is-a-valid-path-in-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1391-check-if-there-is-a-valid-path-in-a-grid) |
| [1559-detect-cycles-in-2d-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1559-detect-cycles-in-2d-grid) |
| [1722-minimize-hamming-distance-after-swap-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1722-minimize-hamming-distance-after-swap-operations) |
| [1992-find-all-groups-of-farmland](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/1992-find-all-groups-of-farmland) |
| [2097-valid-arrangement-of-pairs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2097-valid-arrangement-of-pairs) |
| [3331-find-subtree-sizes-after-changes](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3331-find-subtree-sizes-after-changes) |
| [3558-number-of-ways-to-assign-edge-weights-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3558-number-of-ways-to-assign-edge-weights-i) |
| [3559-number-of-ways-to-assign-edge-weights-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3559-number-of-ways-to-assign-edge-weights-ii) |
| [3619-count-islands-with-total-value-divisible-by-k](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3619-count-islands-with-total-value-divisible-by-k) |
| [3841-palindromic-path-queries-in-a-tree](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3841-palindromic-path-queries-in-a-tree) |
## Breadth-First Search
|  |
| ------- |
| [0672-bulb-switcher-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/0672-bulb-switcher-ii) |
| [1202-smallest-string-with-swaps](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1202-smallest-string-with-swaps) |
| [1203-sort-items-by-groups-respecting-dependencies](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1203-sort-items-by-groups-respecting-dependencies) |
| [1254-number-of-closed-islands](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1254-number-of-closed-islands) |
| [1267-count-servers-that-communicate](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1267-count-servers-that-communicate) |
| [1306-jump-game-iii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1306-jump-game-iii) |
| [1345-jump-game-iv](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1345-jump-game-iv) |
| [1391-check-if-there-is-a-valid-path-in-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1391-check-if-there-is-a-valid-path-in-a-grid) |
| [1559-detect-cycles-in-2d-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1559-detect-cycles-in-2d-grid) |
| [1992-find-all-groups-of-farmland](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/1992-find-all-groups-of-farmland) |
| [3619-count-islands-with-total-value-divisible-by-k](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3619-count-islands-with-total-value-divisible-by-k) |
| [3629-minimum-jumps-to-reach-end-via-prime-teleportation](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3629-minimum-jumps-to-reach-end-via-prime-teleportation) |
## Union-Find
|  |
| ------- |
| [1202-smallest-string-with-swaps](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1202-smallest-string-with-swaps) |
| [1254-number-of-closed-islands](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1254-number-of-closed-islands) |
| [1267-count-servers-that-communicate](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1267-count-servers-that-communicate) |
| [1391-check-if-there-is-a-valid-path-in-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1391-check-if-there-is-a-valid-path-in-a-grid) |
| [1559-detect-cycles-in-2d-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1559-detect-cycles-in-2d-grid) |
| [1722-minimize-hamming-distance-after-swap-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1722-minimize-hamming-distance-after-swap-operations) |
| [2076-process-restricted-friend-requests](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2076-process-restricted-friend-requests) |
| [3619-count-islands-with-total-value-divisible-by-k](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3619-count-islands-with-total-value-divisible-by-k) |
## Matrix
|  |
| ------- |
| [0048-rotate-image](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0048-rotate-image) |
| [1254-number-of-closed-islands](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1254-number-of-closed-islands) |
| [1267-count-servers-that-communicate](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1267-count-servers-that-communicate) |
| [1391-check-if-there-is-a-valid-path-in-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1391-check-if-there-is-a-valid-path-in-a-grid) |
| [1559-detect-cycles-in-2d-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1559-detect-cycles-in-2d-grid) |
| [1594-maximum-non-negative-product-in-a-matrix](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1594-maximum-non-negative-product-in-a-matrix) |
| [1861-rotating-the-box](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1861-rotating-the-box) |
| [1914-cyclically-rotating-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1914-cyclically-rotating-a-grid) |
| [1992-find-all-groups-of-farmland](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/1992-find-all-groups-of-farmland) |
| [2033-minimum-operations-to-make-a-uni-value-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2033-minimum-operations-to-make-a-uni-value-grid) |
| [2088-count-fertile-pyramids-in-a-land](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2088-count-fertile-pyramids-in-a-land) |
| [3225-maximum-score-from-grid-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3225-maximum-score-from-grid-operations) |
| [3567-minimum-absolute-difference-in-sliding-submatrix](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3567-minimum-absolute-difference-in-sliding-submatrix) |
| [3619-count-islands-with-total-value-divisible-by-k](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3619-count-islands-with-total-value-divisible-by-k) |
| [3643-flip-square-submatrix-vertically](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3643-flip-square-submatrix-vertically) |
| [3665-twisted-mirror-path-count](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3665-twisted-mirror-path-count) |
| [3742-maximum-path-score-in-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3742-maximum-path-score-in-a-grid) |
| [3882-minimum-xor-path-in-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3882-minimum-xor-path-in-a-grid) |
## Dynamic Programming
|  |
| ------- |
| [0396-rotate-function](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0396-rotate-function) |
| [0788-rotated-digits](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0788-rotated-digits) |
| [1340-jump-game-v](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1340-jump-game-v) |
| [1524-number-of-sub-arrays-with-odd-sum](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1524-number-of-sub-arrays-with-odd-sum) |
| [1594-maximum-non-negative-product-in-a-matrix](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1594-maximum-non-negative-product-in-a-matrix) |
| [1871-jump-game-vii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1871-jump-game-vii) |
| [2060-check-if-an-original-string-exists-given-two-encoded-strings](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2060-check-if-an-original-string-exists-given-two-encoded-strings) |
| [2086-minimum-number-of-food-buckets-to-feed-the-hamsters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2086-minimum-number-of-food-buckets-to-feed-the-hamsters) |
| [2088-count-fertile-pyramids-in-a-land](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2088-count-fertile-pyramids-in-a-land) |
| [2262-total-appeal-of-a-string](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2262-total-appeal-of-a-string) |
| [2770-maximum-number-of-jumps-to-reach-the-last-index](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2770-maximum-number-of-jumps-to-reach-the-last-index) |
| [2911-minimum-changes-to-make-k-semi-palindromes](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2911-minimum-changes-to-make-k-semi-palindromes) |
| [3041-maximize-consecutive-elements-in-an-array-after-modification](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3041-maximize-consecutive-elements-in-an-array-after-modification) |
| [3129-find-all-possible-stable-binary-arrays-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3129-find-all-possible-stable-binary-arrays-i) |
| [3225-maximum-score-from-grid-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3225-maximum-score-from-grid-operations) |
| [3500-minimum-cost-to-divide-array-into-subarrays](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3500-minimum-cost-to-divide-array-into-subarrays) |
| [3505-minimum-operations-to-make-elements-within-k-subarrays-equal](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3505-minimum-operations-to-make-elements-within-k-subarrays-equal) |
| [3530-maximum-profit-from-valid-topological-order-in-dag](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3530-maximum-profit-from-valid-topological-order-in-dag) |
| [3559-number-of-ways-to-assign-edge-weights-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3559-number-of-ways-to-assign-edge-weights-ii) |
| [3660-jump-game-ix](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3660-jump-game-ix) |
| [3665-twisted-mirror-path-count](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3665-twisted-mirror-path-count) |
| [3693-climbing-stairs-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3693-climbing-stairs-ii) |
| [3700-number-of-zigzag-arrays-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3700-number-of-zigzag-arrays-ii) |
| [3738-longest-non-decreasing-subarray-after-replacing-at-most-one-element](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3738-longest-non-decreasing-subarray-after-replacing-at-most-one-element) |
| [3742-maximum-path-score-in-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3742-maximum-path-score-in-a-grid) |
| [3751-total-waviness-of-numbers-in-range-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3751-total-waviness-of-numbers-in-range-i) |
| [3753-total-waviness-of-numbers-in-range-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3753-total-waviness-of-numbers-in-range-ii) |
| [3882-minimum-xor-path-in-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3882-minimum-xor-path-in-a-grid) |
| [3946-maximum-number-of-items-from-sale-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3946-maximum-number-of-items-from-sale-i) |
## Divide and Conquer
|  |
| ------- |
| [3841-palindromic-path-queries-in-a-tree](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3841-palindromic-path-queries-in-a-tree) |
## Tree
|  |
| ------- |
| [2196-create-binary-tree-from-descriptions](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2196-create-binary-tree-from-descriptions) |
| [3331-find-subtree-sizes-after-changes](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3331-find-subtree-sizes-after-changes) |
| [3558-number-of-ways-to-assign-edge-weights-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3558-number-of-ways-to-assign-edge-weights-i) |
| [3559-number-of-ways-to-assign-edge-weights-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3559-number-of-ways-to-assign-edge-weights-ii) |
| [3841-palindromic-path-queries-in-a-tree](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3841-palindromic-path-queries-in-a-tree) |
## Binary Indexed Tree
|  |
| ------- |
| [3161-block-placement-queries](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3161-block-placement-queries) |
| [3841-palindromic-path-queries-in-a-tree](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3841-palindromic-path-queries-in-a-tree) |
## Segment Tree
|  |
| ------- |
| [3161-block-placement-queries](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3161-block-placement-queries) |
| [3420-count-non-decreasing-subarrays-after-k-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3420-count-non-decreasing-subarrays-after-k-operations) |
| [3691-maximum-total-subarray-value-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3691-maximum-total-subarray-value-ii) |
| [3841-palindromic-path-queries-in-a-tree](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3841-palindromic-path-queries-in-a-tree) |
## Graph Theory
|  |
| ------- |
| [1203-sort-items-by-groups-respecting-dependencies](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1203-sort-items-by-groups-respecting-dependencies) |
| [1791-find-center-of-star-graph](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/1791-find-center-of-star-graph) |
| [2076-process-restricted-friend-requests](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2076-process-restricted-friend-requests) |
| [2097-valid-arrangement-of-pairs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2097-valid-arrangement-of-pairs) |
| [3530-maximum-profit-from-valid-topological-order-in-dag](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3530-maximum-profit-from-valid-topological-order-in-dag) |
| [3970-shortest-path-with-at-most-k-consecutive-identical-characters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3970-shortest-path-with-at-most-k-consecutive-identical-characters) |
## Heap (Priority Queue)
|  |
| ------- |
| [1606-find-servers-that-handled-most-number-of-requests](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1606-find-servers-that-handled-most-number-of-requests) |
| [1882-process-tasks-using-servers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1882-process-tasks-using-servers) |
| [3505-minimum-operations-to-make-elements-within-k-subarrays-equal](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3505-minimum-operations-to-make-elements-within-k-subarrays-equal) |
| [3691-maximum-total-subarray-value-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3691-maximum-total-subarray-value-ii) |
| [3947-maximum-number-of-items-from-sale-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3947-maximum-number-of-items-from-sale-ii) |
| [3970-shortest-path-with-at-most-k-consecutive-identical-characters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3970-shortest-path-with-at-most-k-consecutive-identical-characters) |
## Shortest Path
|  |
| ------- |
| [3970-shortest-path-with-at-most-k-consecutive-identical-characters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3970-shortest-path-with-at-most-k-consecutive-identical-characters) |
## Sorting
|  |
| ------- |
| [0462-minimum-moves-to-equal-array-elements-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0462-minimum-moves-to-equal-array-elements-ii) |
| [1202-smallest-string-with-swaps](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1202-smallest-string-with-swaps) |
| [1340-jump-game-v](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1340-jump-game-v) |
| [1385-find-the-distance-value-between-two-arrays](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1385-find-the-distance-value-between-two-arrays) |
| [1665-minimum-initial-energy-to-finish-tasks](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1665-minimum-initial-energy-to-finish-tasks) |
| [2033-minimum-operations-to-make-a-uni-value-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2033-minimum-operations-to-make-a-uni-value-grid) |
| [2126-destroying-asteroids](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2126-destroying-asteroids) |
| [2144-minimum-cost-of-buying-candies-with-discount](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2144-minimum-cost-of-buying-candies-with-discount) |
| [2567-minimum-score-by-changing-two-elements](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2567-minimum-score-by-changing-two-elements) |
| [2747-count-zero-request-servers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2747-count-zero-request-servers) |
| [2784-check-if-array-is-good](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2784-check-if-array-is-good) |
| [3041-maximize-consecutive-elements-in-an-array-after-modification](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3041-maximize-consecutive-elements-in-an-array-after-modification) |
| [3464-maximize-the-distance-between-points-on-a-square](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3464-maximize-the-distance-between-points-on-a-square) |
| [3545-minimum-deletions-for-at-most-k-distinct-characters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3545-minimum-deletions-for-at-most-k-distinct-characters) |
| [3567-minimum-absolute-difference-in-sliding-submatrix](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3567-minimum-absolute-difference-in-sliding-submatrix) |
| [3633-earliest-finish-time-for-land-and-water-rides-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3633-earliest-finish-time-for-land-and-water-rides-i) |
| [3635-earliest-finish-time-for-land-and-water-rides-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3635-earliest-finish-time-for-land-and-water-rides-ii) |
| [3732-maximum-product-of-three-elements-after-one-replacement](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3732-maximum-product-of-three-elements-after-one-replacement) |
| [3842-toggle-light-bulbs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3842-toggle-light-bulbs) |
| [3947-maximum-number-of-items-from-sale-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3947-maximum-number-of-items-from-sale-ii) |
## Linked List
|  |
| ------- |
| [0002-add-two-numbers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0002-add-two-numbers) |
| [0061-rotate-list](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0061-rotate-list) |
## Recursion
|  |
| ------- |
| [0002-add-two-numbers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0002-add-two-numbers) |
## Hash Table
|  |
| ------- |
| [1202-smallest-string-with-swaps](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1202-smallest-string-with-swaps) |
| [1345-jump-game-iv](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1345-jump-game-iv) |
| [1357-apply-discount-every-n-orders](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1357-apply-discount-every-n-orders) |
| [1674-minimum-moves-to-make-array-complementary](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1674-minimum-moves-to-make-array-complementary) |
| [1796-second-largest-digit-in-a-string](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/1796-second-largest-digit-in-a-string) |
| [2053-kth-distinct-string-in-an-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2053-kth-distinct-string-in-an-array) |
| [2196-create-binary-tree-from-descriptions](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2196-create-binary-tree-from-descriptions) |
| [2262-total-appeal-of-a-string](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2262-total-appeal-of-a-string) |
| [2295-replace-elements-in-an-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2295-replace-elements-in-an-array) |
| [2301-match-substring-after-replacement](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2301-match-substring-after-replacement) |
| [2540-minimum-common-value](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2540-minimum-common-value) |
| [2615-sum-of-distances](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2615-sum-of-distances) |
| [2657-find-the-prefix-common-array-of-two-arrays](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2657-find-the-prefix-common-array-of-two-arrays) |
| [2747-count-zero-request-servers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2747-count-zero-request-servers) |
| [2784-check-if-array-is-good](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2784-check-if-array-is-good) |
| [3043-find-the-length-of-the-longest-common-prefix](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3043-find-the-length-of-the-longest-common-prefix) |
| [3120-count-the-number-of-special-characters-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3120-count-the-number-of-special-characters-i) |
| [3121-count-the-number-of-special-characters-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3121-count-the-number-of-special-characters-ii) |
| [3331-find-subtree-sizes-after-changes](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3331-find-subtree-sizes-after-changes) |
| [3505-minimum-operations-to-make-elements-within-k-subarrays-equal](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3505-minimum-operations-to-make-elements-within-k-subarrays-equal) |
| [3545-minimum-deletions-for-at-most-k-distinct-characters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3545-minimum-deletions-for-at-most-k-distinct-characters) |
| [3629-minimum-jumps-to-reach-end-via-prime-teleportation](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3629-minimum-jumps-to-reach-end-via-prime-teleportation) |
| [3761-minimum-absolute-distance-between-mirror-pairs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3761-minimum-absolute-distance-between-mirror-pairs) |
| [3842-toggle-light-bulbs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3842-toggle-light-bulbs) |
| [3934-smallest-unique-subarray](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3934-smallest-unique-subarray) |
| [3941-password-strength](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3941-password-strength) |
## Sliding Window
|  |
| ------- |
| [1871-jump-game-vii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1871-jump-game-vii) |
| [2747-count-zero-request-servers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2747-count-zero-request-servers) |
| [3364-minimum-positive-sum-subarray](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3364-minimum-positive-sum-subarray) |
| [3411-maximum-subarray-with-equal-products](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3411-maximum-subarray-with-equal-products) |
| [3420-count-non-decreasing-subarrays-after-k-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3420-count-non-decreasing-subarrays-after-k-operations) |
| [3505-minimum-operations-to-make-elements-within-k-subarrays-equal](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3505-minimum-operations-to-make-elements-within-k-subarrays-equal) |
## Two Pointers
|  |
| ------- |
| [0061-rotate-list](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0061-rotate-list) |
| [1385-find-the-distance-value-between-two-arrays](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1385-find-the-distance-value-between-two-arrays) |
| [1855-maximum-distance-between-a-pair-of-values](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1855-maximum-distance-between-a-pair-of-values) |
| [1861-rotating-the-box](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1861-rotating-the-box) |
| [1961-check-if-string-is-a-prefix-of-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/1961-check-if-string-is-a-prefix-of-array) |
| [2161-partition-array-according-to-given-pivot](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2161-partition-array-according-to-given-pivot) |
| [2540-minimum-common-value](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2540-minimum-common-value) |
| [2911-minimum-changes-to-make-k-semi-palindromes](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2911-minimum-changes-to-make-k-semi-palindromes) |
| [3633-earliest-finish-time-for-land-and-water-rides-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3633-earliest-finish-time-for-land-and-water-rides-i) |
| [3635-earliest-finish-time-for-land-and-water-rides-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3635-earliest-finish-time-for-land-and-water-rides-ii) |
| [3643-flip-square-submatrix-vertically](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3643-flip-square-submatrix-vertically) |
| [3884-first-matching-character-from-both-ends](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3884-first-matching-character-from-both-ends) |
| [3940-limit-occurrences-in-sorted-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3940-limit-occurrences-in-sorted-array) |
| [3983-subsequence-after-one-replacement](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3983-subsequence-after-one-replacement) |
## Binary Search
|  |
| ------- |
| [0033-search-in-rotated-sorted-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0033-search-in-rotated-sorted-array) |
| [0153-find-minimum-in-rotated-sorted-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0153-find-minimum-in-rotated-sorted-array) |
| [0154-find-minimum-in-rotated-sorted-array-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0154-find-minimum-in-rotated-sorted-array-ii) |
| [0278-first-bad-version](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/0278-first-bad-version) |
| [1201-ugly-number-iii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1201-ugly-number-iii) |
| [1385-find-the-distance-value-between-two-arrays](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1385-find-the-distance-value-between-two-arrays) |
| [1855-maximum-distance-between-a-pair-of-values](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1855-maximum-distance-between-a-pair-of-values) |
| [2540-minimum-common-value](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2540-minimum-common-value) |
| [3161-block-placement-queries](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3161-block-placement-queries) |
| [3464-maximize-the-distance-between-points-on-a-square](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3464-maximize-the-distance-between-points-on-a-square) |
| [3633-earliest-finish-time-for-land-and-water-rides-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3633-earliest-finish-time-for-land-and-water-rides-i) |
| [3635-earliest-finish-time-for-land-and-water-rides-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3635-earliest-finish-time-for-land-and-water-rides-ii) |
| [3934-smallest-unique-subarray](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3934-smallest-unique-subarray) |
## Counting
|  |
| ------- |
| [1221-split-a-string-in-balanced-strings](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1221-split-a-string-in-balanced-strings) |
| [1267-count-servers-that-communicate](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1267-count-servers-that-communicate) |
| [2053-kth-distinct-string-in-an-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2053-kth-distinct-string-in-an-array) |
| [2833-furthest-point-from-origin](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2833-furthest-point-from-origin) |
| [3545-minimum-deletions-for-at-most-k-distinct-characters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3545-minimum-deletions-for-at-most-k-distinct-characters) |
## Simulation
|  |
| ------- |
| [1606-find-servers-that-handled-most-number-of-requests](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1606-find-servers-that-handled-most-number-of-requests) |
| [1914-cyclically-rotating-a-grid](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1914-cyclically-rotating-a-grid) |
| [2161-partition-array-according-to-given-pivot](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2161-partition-array-according-to-given-pivot) |
| [2243-calculate-digit-sum-of-a-string](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2243-calculate-digit-sum-of-a-string) |
| [2295-replace-elements-in-an-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2295-replace-elements-in-an-array) |
| [2553-separate-the-digits-in-an-array](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2553-separate-the-digits-in-an-array) |
| [3360-stone-removal-game](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3360-stone-removal-game) |
| [3561-resulting-string-after-adjacent-removals](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3561-resulting-string-after-adjacent-removals) |
| [3838-weighted-word-mapping](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3838-weighted-word-mapping) |
| [3842-toggle-light-bulbs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3842-toggle-light-bulbs) |
| [3894-traffic-signal-color](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3894-traffic-signal-color) |
## Ordered Set
|  |
| ------- |
| [1606-find-servers-that-handled-most-number-of-requests](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1606-find-servers-that-handled-most-number-of-requests) |
| [3161-block-placement-queries](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3161-block-placement-queries) |
## Greedy
|  |
| ------- |
| [1221-split-a-string-in-balanced-strings](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1221-split-a-string-in-balanced-strings) |
| [1665-minimum-initial-energy-to-finish-tasks](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1665-minimum-initial-energy-to-finish-tasks) |
| [2086-minimum-number-of-food-buckets-to-feed-the-hamsters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2086-minimum-number-of-food-buckets-to-feed-the-hamsters) |
| [2126-destroying-asteroids](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2126-destroying-asteroids) |
| [2144-minimum-cost-of-buying-candies-with-discount](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2144-minimum-cost-of-buying-candies-with-discount) |
| [2567-minimum-score-by-changing-two-elements](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2567-minimum-score-by-changing-two-elements) |
| [3545-minimum-deletions-for-at-most-k-distinct-characters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3545-minimum-deletions-for-at-most-k-distinct-characters) |
| [3633-earliest-finish-time-for-land-and-water-rides-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3633-earliest-finish-time-for-land-and-water-rides-i) |
| [3635-earliest-finish-time-for-land-and-water-rides-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3635-earliest-finish-time-for-land-and-water-rides-ii) |
| [3689-maximum-total-subarray-value-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3689-maximum-total-subarray-value-i) |
| [3691-maximum-total-subarray-value-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3691-maximum-total-subarray-value-ii) |
| [3732-maximum-product-of-three-elements-after-one-replacement](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3732-maximum-product-of-three-elements-after-one-replacement) |
| [3789-minimum-cost-to-acquire-required-items](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3789-minimum-cost-to-acquire-required-items) |
| [3946-maximum-number-of-items-from-sale-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3946-maximum-number-of-items-from-sale-i) |
| [3947-maximum-number-of-items-from-sale-ii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3947-maximum-number-of-items-from-sale-ii) |
## Stack
|  |
| ------- |
| [2104-sum-of-subarray-ranges](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2104-sum-of-subarray-ranges) |
| [3420-count-non-decreasing-subarrays-after-k-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3420-count-non-decreasing-subarrays-after-k-operations) |
| [3561-resulting-string-after-adjacent-removals](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3561-resulting-string-after-adjacent-removals) |
## Queue
|  |
| ------- |
| [3420-count-non-decreasing-subarrays-after-k-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3420-count-non-decreasing-subarrays-after-k-operations) |
## Monotonic Stack
|  |
| ------- |
| [2104-sum-of-subarray-ranges](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/2104-sum-of-subarray-ranges) |
| [3420-count-non-decreasing-subarrays-after-k-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3420-count-non-decreasing-subarrays-after-k-operations) |
## Monotonic Queue
|  |
| ------- |
| [3420-count-non-decreasing-subarrays-after-k-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3420-count-non-decreasing-subarrays-after-k-operations) |
## Prefix Sum
|  |
| ------- |
| [1352-product-of-the-last-k-numbers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1352-product-of-the-last-k-numbers) |
| [1524-number-of-sub-arrays-with-odd-sum](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1524-number-of-sub-arrays-with-odd-sum) |
| [1674-minimum-moves-to-make-array-complementary](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1674-minimum-moves-to-make-array-complementary) |
| [1871-jump-game-vii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1871-jump-game-vii) |
| [2256-minimum-average-difference](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2256-minimum-average-difference) |
| [2574-left-and-right-sum-differences](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2574-left-and-right-sum-differences) |
| [2615-sum-of-distances](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2615-sum-of-distances) |
| [3129-find-all-possible-stable-binary-arrays-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3129-find-all-possible-stable-binary-arrays-i) |
| [3225-maximum-score-from-grid-operations](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3225-maximum-score-from-grid-operations) |
| [3364-minimum-positive-sum-subarray](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3364-minimum-positive-sum-subarray) |
| [3500-minimum-cost-to-divide-array-into-subarrays](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3500-minimum-cost-to-divide-array-into-subarrays) |
| [3964-minimum-lights-to-illuminate-a-road](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3964-minimum-lights-to-illuminate-a-road) |
## Trie
|  |
| ------- |
| [2452-words-within-two-edits-of-dictionary](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2452-words-within-two-edits-of-dictionary) |
| [3043-find-the-length-of-the-longest-common-prefix](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3043-find-the-length-of-the-longest-common-prefix) |
| [3093-longest-common-suffix-queries](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3093-longest-common-suffix-queries) |
## Backtracking
|  |
| ------- |
| [1415-the-k-th-lexicographical-string-of-all-happy-strings-of-length-n](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1415-the-k-th-lexicographical-string-of-all-happy-strings-of-length-n) |
## Geometry
|  |
| ------- |
| [3464-maximize-the-distance-between-points-on-a-square](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3464-maximize-the-distance-between-points-on-a-square) |
## String Matching
|  |
| ------- |
| [0796-rotate-string](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/0796-rotate-string) |
| [2301-match-substring-after-replacement](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2301-match-substring-after-replacement) |
## Number Theory
|  |
| ------- |
| [1201-ugly-number-iii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1201-ugly-number-iii) |
| [3411-maximum-subarray-with-equal-products](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3411-maximum-subarray-with-equal-products) |
| [3629-minimum-jumps-to-reach-end-via-prime-teleportation](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3629-minimum-jumps-to-reach-end-via-prime-teleportation) |
## Enumeration
|  |
| ------- |
| [3411-maximum-subarray-with-equal-products](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3411-maximum-subarray-with-equal-products) |
| [3751-total-waviness-of-numbers-in-range-i](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3751-total-waviness-of-numbers-in-range-i) |
| [3872-longest-arithmetic-sequence-after-changing-at-most-one-element](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3872-longest-arithmetic-sequence-after-changing-at-most-one-element) |
## Binary Tree
|  |
| ------- |
| [2196-create-binary-tree-from-descriptions](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2196-create-binary-tree-from-descriptions) |
## Design
|  |
| ------- |
| [1352-product-of-the-last-k-numbers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1352-product-of-the-last-k-numbers) |
| [1357-apply-discount-every-n-orders](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1357-apply-discount-every-n-orders) |
## Data Stream
|  |
| ------- |
| [1352-product-of-the-last-k-numbers](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1352-product-of-the-last-k-numbers) |
## Rolling Hash
|  |
| ------- |
| [3934-smallest-unique-subarray](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3934-smallest-unique-subarray) |
## Suffix Array
|  |
| ------- |
| [3934-smallest-unique-subarray](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3934-smallest-unique-subarray) |
## Hash Function
|  |
| ------- |
| [3934-smallest-unique-subarray](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/3934-smallest-unique-subarray) |
## Combinatorics
|  |
| ------- |
| [1201-ugly-number-iii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1201-ugly-number-iii) |
## Least Common Multiple
|  |
| ------- |
| [1201-ugly-number-iii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1201-ugly-number-iii) |
## Euclidean Algorithm
|  |
| ------- |
| [1201-ugly-number-iii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1201-ugly-number-iii) |
## Greatest Common Divisor
|  |
| ------- |
| [1201-ugly-number-iii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1201-ugly-number-iii) |
## Inclusion-Exclusion Principle
|  |
| ------- |
| [1201-ugly-number-iii](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1201-ugly-number-iii) |
## Topological Sort
|  |
| ------- |
| [1203-sort-items-by-groups-respecting-dependencies](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1203-sort-items-by-groups-respecting-dependencies) |
| [3530-maximum-profit-from-valid-topological-order-in-dag](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3530-maximum-profit-from-valid-topological-order-in-dag) |
## Directed Acyclic Graph
|  |
| ------- |
| [1203-sort-items-by-groups-respecting-dependencies](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/1203-sort-items-by-groups-respecting-dependencies) |
## Eulerian Circuit
|  |
| ------- |
| [2097-valid-arrangement-of-pairs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2097-valid-arrangement-of-pairs) |
## Eulerian Path
|  |
| ------- |
| [2097-valid-arrangement-of-pairs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2097-valid-arrangement-of-pairs) |
## Semi-Eulerian Graph
|  |
| ------- |
| [1844-replace-all-digits-with-characters](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/1844-replace-all-digits-with-characters) |
| [2097-valid-arrangement-of-pairs](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/main/2097-valid-arrangement-of-pairs) |
## Li Chao Tree
|  |
| ------- |
| [3500-minimum-cost-to-divide-array-into-subarrays](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3500-minimum-cost-to-divide-array-into-subarrays) |
## Brainteaser
|  |
| ------- |
| [0319-bulb-switcher](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/0319-bulb-switcher) |
## Bitmask
|  |
| ------- |
| [3530-maximum-profit-from-valid-topological-order-in-dag](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/3530-maximum-profit-from-valid-topological-order-in-dag) |
## Interactive
|  |
| ------- |
| [0278-first-bad-version](https://github.com/Abhishek7439/Complete-DSA-Preparation/tree/master/0278-first-bad-version) |
<!---LeetCode Topics End-->

</details>

<a name="dsa-files"></a>

## Folder structure

Open a numbered folder to read its statement. The source file next to it contains the submission. This excerpt shows three examples.

```text
Complete-DSA-Preparation/
├── 0061-rotate-list/
│   ├── README.md
│   └── 0061-rotate-list.java
├── 1306-jump-game-iii/
│   ├── README.md
│   └── 1306-jump-game-iii.java
├── 3842-toggle-light-bulbs/
│   ├── README.md
│   └── 3842-toggle-light-bulbs.py
├── …
├── README.md
└── stats.json
```

<a name="dsa-contribute"></a>

## Contributing

1. [Fork this repository](https://github.com/Abhishek7439/Complete-DSA-Preparation/fork) and create a branch for one problem or correction.
2. Follow the existing numbered-folder convention. Link the original statement and describe the key decision in your solution.
3. Test a typical input and a boundary case. Include expected outputs, runtime, and auxiliary space.
4. [Open a pull request](https://github.com/Abhishek7439/Complete-DSA-Preparation/compare) and explain what changed. For a bug fix, include the smallest input that reproduced the bug.

<a name="dsa-history"></a>

## Star history

If you use this guide for revision, [star the repository](https://github.com/Abhishek7439/Complete-DSA-Preparation) so you can find it before your next interview.

<p align="center"><a href="https://github.com/Abhishek7439/Complete-DSA-Preparation/stargazers"><picture><source media="(max-width: 600px)" srcset="./assets/readme/star-history-mobile.svg"><img src="./assets/readme/star-history.svg" width="100%" alt="One new GitHub star in the week of October 18, 2026. The next seven weeks through December 12 recorded zero new stars."></picture></a></p>

[Weekly GitHub data](https://api.github.com/repos/Abhishek7439/Complete-DSA-Preparation/stargazers/history) · [Live star history](https://www.star-history.com/#Abhishek7439/Complete-DSA-Preparation&Date) · [Back to top](#dsa-top)

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&amp;color=0:101B30,75:253B59,100:FFBE49&amp;height=5&amp;section=footer" width="100%" alt="End of the study guide"></p>
