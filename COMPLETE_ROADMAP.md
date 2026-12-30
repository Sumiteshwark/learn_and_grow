**Last Updated:** December 2026  
**Author:** SUMITESHWAR KUMAR

---

# 🗺️ DSA + LLD + System Design — Complete Learning Roadmap

> Goal: Build deep understanding of Data Structures, Algorithms, OOP, LLD, Computer Fundamentals, and System Design.
>
> For every topic, don't just learn **what it is**. Learn **why it exists, what problem it solves, how it works internally, when to use it, when not to use it, alternatives, trade-offs, complexity, failure modes, and real-world usage.**

**Legend:** unmarked items are the core pass. Items marked *(optional)* are second-pass depth — come back to them after the core. Subsections with "Python" in the title cover how the topic looks in Python specifically.

## Table of Contents

**Part I — Data Structures & Algorithms**

- [1. Foundations & Linear Data Structures](#1-foundations-linear-data-structures)
- [2. Hash Tables](#2-hash-tables)
- [3. Recursion & Backtracking](#3-recursion-backtracking)
- [4. Trees](#4-trees)
- [5. Binary Search Tree (BST)](#5-binary-search-tree-bst)
- [6. Balanced Trees](#6-balanced-trees)
- [7. Heaps / Priority Queues](#7-heaps-priority-queues)
- [8. Tries](#8-tries)
- [9. Graphs](#9-graphs)
- [10. Graph Algorithms](#10-graph-algorithms)
- [11. Shortest Path Algorithms](#11-shortest-path-algorithms)
- [12. Sorting](#12-sorting)
- [13. Searching](#13-searching)
- [14. Algorithmic Problem-Solving Patterns](#14-algorithmic-problem-solving-patterns)
- [15. Greedy Algorithms](#15-greedy-algorithms)
- [16. Dynamic Programming](#16-dynamic-programming)
- [17. Divide and Conquer](#17-divide-and-conquer)
- [18. Advanced DSA Topics](#18-advanced-dsa-topics)

**Part II — OOP & Low-Level Design**

- [19. Object-Oriented Programming](#19-object-oriented-programming)
- [20. SOLID Principles](#20-solid-principles)
- [21. Design Patterns](#21-design-patterns)
- [22. Low-Level Design (LLD)](#22-low-level-design-lld)

**Part III — CS Fundamentals & Databases**

- [23. Operating Systems](#23-operating-systems)
- [24. Computer Networking Fundamentals](#24-computer-networking-fundamentals)
- [25. Web Architecture Fundamentals](#25-web-architecture-fundamentals)
- [26. Databases](#26-databases)
- [27. Database Scaling](#27-database-scaling)
- [28. NoSQL & Specialized Data Stores](#28-nosql-specialized-data-stores)

**Part IV — System Design: Core Building Blocks & Distributed Systems**

- [29. Caching](#29-caching)
- [30. Redis](#30-redis)
- [31. Message Queues](#31-message-queues)
- [32. Kafka / Event Streaming](#32-kafka-event-streaming)
- [33. Load Balancing](#33-load-balancing)
- [34. CDN](#34-cdn)
- [35. Distributed Systems Fundamentals](#35-distributed-systems-fundamentals)
- [36. Reliability & Fault Tolerance](#36-reliability-fault-tolerance)
- [37. Scalability](#37-scalability)
- [38. Microservices](#38-microservices)
- [39. Service Discovery](#39-service-discovery)
- [40. Event-Driven Architecture](#40-event-driven-architecture)
- [41. Observability](#41-observability)
- [42. Security Fundamentals](#42-security-fundamentals)
- [43. Storage & File Systems](#43-storage-file-systems)

**Part V — System Design: More Building Blocks**

- [44. Rate Limiting](#44-rate-limiting)
- [45. Unique ID Generation](#45-unique-id-generation)
- [46. Probabilistic Data Structures](#46-probabilistic-data-structures)
- [47. Search & Indexing](#47-search-indexing)
- [48. Geospatial Indexing](#48-geospatial-indexing)
- [49. Batch & Stream Processing](#49-batch-stream-processing)
- [50. Real-Time Delivery & Fan-out](#50-real-time-delivery-fan-out)
- [51. Background Jobs, Scheduling & Workflows](#51-background-jobs-scheduling-workflows)
- [52. Media Processing & Streaming](#52-media-processing-streaming)

**Part VI — Operations & Emerging Topics**

- [53. Deployment & Operations](#53-deployment-operations)
- [54. AI-Era Systems (Optional / Emerging)](#54-ai-era-systems-optional-emerging)

**Part VII — System Design Practice**

- [55. Common System Design Patterns](#55-common-system-design-patterns)
- [56. Back-of-Envelope Estimation](#56-back-of-envelope-estimation)
- [57. System Design Methodology](#57-system-design-methodology)
- [58. System Design Case Studies](#58-system-design-case-studies)

**Part VIII — Wrap-up**

- [59. The "Why" Checklist](#59-the-why-checklist)
- [60. Overall Learning Structure](#60-overall-learning-structure)
- [61. Final Master Checklist](#61-final-master-checklist)
- [62. The Final Goal](#62-the-final-goal)
- [Appendix: Study Resources (checked December 2026)](#appendix-study-resources-checked-december-2026)

## Suggested Study Order

Section numbers are for reference, not a strict order.

- **DSA:** 1.1 → 1.7 (Python toolkit) → 1.2–1.3 with the array/string patterns in 14 → 2 → 1.4–1.6 → 3 and 17 → 12 → 13 → 4–8 → 9–11 → 15 → 16 → 1.8–1.9 → 18 last; return to the rest of 14 as each structure is covered.
- **LLD:** 19 → 20 → 21 → 23.1–23.2 and 23.5 (prerequisites for 22.4) → 22, then one 22.5 problem at a time under a 90-minute clock.
- **HLD:** 23–26 → 35–37 → 27–34 → 56–57, then start the case studies (58) alongside everything that follows → 43–52 → 38–42 → 53 → 55 → 54 last.

---

# 1. Foundations & Linear Data Structures

## 1.1 Complexity Analysis

- [ ] What is an algorithm?
- [ ] What is time complexity?
- [ ] What is space complexity?
- [ ] Big-O notation
- [ ] Big-Ω notation
- [ ] Big-Θ notation
- [ ] Best, average, and worst case
- [ ] Amortized analysis
- [ ] Time vs space trade-offs
- [ ] Analyze nested loops
- [ ] Analyze recursive algorithms
- [ ] Recurrence relations
- [ ] Master theorem
- [ ] Complexity of common operations
- [ ] Common growth rates (log n → n → n log n → n² → 2ⁿ → n!)
- [ ] Inferring target complexity from input constraints

---

## 1.2 Arrays

- [ ] Static arrays
- [ ] Dynamic arrays
- [ ] How dynamic arrays work internally
- [ ] Array memory layout
- [ ] Random access
- [ ] Insertion/deletion costs
- [ ] Resizing
- [ ] Array vs linked list
- [ ] Array vs hash table
- [ ] Multidimensional arrays
- [ ] Matrix traversal (spiral, rotate, diagonals)
- [ ] In-place operations (reverse, rotate, partition)
- [ ] Prefix sums
- [ ] Difference arrays
- [ ] Prefix / suffix precomputation beyond sums (product except self; running max from both ends: trapping rain water)
- [ ] Kadane's algorithm (maximum subarray)
- [ ] Kadane variants (maximum product subarray, circular subarray)
- [ ] In-place marking in O(1) extra space (set matrix zeroes; index as a hash key by sign flip)
- [ ] Boyer–Moore majority vote; next permutation *(optional)*

---

## 1.3 Strings

- [ ] String representation in memory
- [ ] Immutable vs mutable strings
- [ ] String manipulation
- [ ] Character frequency
- [ ] String comparison
- [ ] Substring vs subsequence
- [ ] Palindromes (two pointers, expand around center)
- [ ] String searching
- [ ] Pattern matching
- [ ] String hashing
- [ ] Rabin-Karp (rolling hash)
- [ ] KMP *(optional)*
- [ ] Trie-based string search
- [ ] String / integer conversion (atoi with overflow clamp, Roman numerals)
- [ ] Digit-by-digit arithmetic with carry (add binary, add / multiply number strings)
- [ ] Encode / decode a list of strings (length prefix)

---

## 1.4 Linked Lists

- [ ] Singly linked list
- [ ] Doubly linked list
- [ ] Circular linked list
- [ ] Node structure
- [ ] Dummy (sentinel) head node
- [ ] Insertion
- [ ] Deletion
- [ ] Searching
- [ ] Traversal
- [ ] Reversing a linked list
- [ ] Reversing a sublist / in k-groups
- [ ] Fast/slow pointers
- [ ] Detecting cycles
- [ ] Finding cycle start (Floyd's algorithm)
- [ ] Finding middle element
- [ ] K-th node from the end (two pointers with a gap)
- [ ] Merging linked lists
- [ ] Intersection of two lists; rotate / partition / reorder a list
- [ ] Deep copy with an old → new node map (copy list with random pointer; clone graph: see 10.1)
- [ ] LRU cache (hash map + doubly linked list)
- [ ] Linked list vs array
- [ ] When linked lists are actually useful

---

## 1.5 Stack

- [ ] Stack concept
- [ ] LIFO
- [ ] Push
- [ ] Pop
- [ ] Peek
- [ ] Stack implementation using array
- [ ] Stack implementation using linked list
- [ ] Applications of stacks
- [ ] Function call stack
- [ ] Expression evaluation
- [ ] Parentheses matching
- [ ] Min stack
- [ ] Monotonic stack
- [ ] Stack overflow

---

## 1.6 Queue

- [ ] Queue concept
- [ ] FIFO
- [ ] Enqueue
- [ ] Dequeue
- [ ] Queue implementation
- [ ] Queue using two stacks
- [ ] Circular queue
- [ ] Deque
- [ ] Priority queue (see 7)
- [ ] Applications of queues
- [ ] Queue vs stack

---

## 1.7 Python for DSA

- [ ] Built-in operation costs (list, dict, set, str, slicing, `in`)
- [ ] List pitfalls: `pop(0)` is O(n), `[[0] * m] * n` aliasing, shallow vs deep copy
- [ ] String building: `''.join()` vs `+=`; `ord` / `chr`
- [ ] `collections`: `deque`, `Counter`, `defaultdict`, `OrderedDict`
- [ ] Hashable keys (tuple, frozenset); `__hash__` / `__eq__`
- [ ] `heapq`: min-heap by default; max-heap via negation or the `*_max` functions (Python 3.14+); tuple tie-breaking; `nlargest` / `nsmallest`
- [ ] No decrease-key in `heapq`: lazy deletion (skip stale entries, e.g. in Dijkstra)
- [ ] `bisect_left` / `bisect_right`
- [ ] No built-in ordered map / sorted set: `sortedcontainers.SortedList` (third-party; available on LeetCode)
- [ ] `sort` / `sorted`: Timsort, stability, `key=`, `functools.cmp_to_key`
- [ ] Recursion limit / `RecursionError`; no tail-call optimization
- [ ] `functools.cache` / `lru_cache` for memoization
- [ ] Backtracking state: copy the path (`path[:]`)
- [ ] Integers: arbitrary precision, `//` and `%` on negatives, 32-bit masking, `pow(a, b, mod)`
- [ ] Graph idioms: `defaultdict(list)` adjacency, direction tuples for grids
- [ ] dict / set internals: open addressing, dict insertion order *(optional)*
- [ ] `itertools` (permutations, combinations, product, accumulate) *(optional)*

---

## 1.8 Bit Manipulation

- [ ] Binary representation, two's complement
- [ ] Bitwise operators and shifts
- [ ] Get / set / clear / toggle a bit
- [ ] XOR tricks (single number, missing number)
- [ ] Counting set bits, power-of-two check
- [ ] Bitmask as a set (subset enumeration) *(optional)*

---

## 1.9 Math Basics

- [ ] GCD / LCM (Euclid)
- [ ] Fast exponentiation (Pow(x, n) by squaring)
- [ ] Integer corner cases (overflow and 32-bit clamping, negative division and modulo, integer square root)
- [ ] Primes, Sieve of Eratosthenes *(optional)*
- [ ] Modular arithmetic *(optional)*
- [ ] Fisher–Yates shuffle, reservoir sampling *(optional)*
- [ ] Geometry basics (squared distances, rectangle overlap, slope via GCD) *(optional)*

---

# 2. Hash Tables

- [ ] What problem does a hash table solve?
- [ ] Hash functions (hashing: mapping keys to bucket indexes)
- [ ] Collisions
- [ ] Collision resolution
  - [ ] Chaining
  - [ ] Open addressing
    - [ ] Linear probing
    - [ ] Quadratic probing
    - [ ] Double hashing
- [ ] Load factor
- [ ] Resizing
- [ ] Rehashing
- [ ] Good vs bad hash functions
- [ ] Average vs worst-case complexity
- [ ] HashMap implementation
- [ ] HashSet
- [ ] Frequency counting / grouping by key
- [ ] Complement lookup (two-sum pattern)
- [ ] Hash table vs array
- [ ] Hash table vs tree
- [ ] When NOT to use a hash table

---

# 3. Recursion & Backtracking

- [ ] What is recursion?
- [ ] Base case
- [ ] Recursive case
- [ ] Call stack
- [ ] Stack frames
- [ ] Recursive complexity
- [ ] Tail recursion
- [ ] Recursion vs iteration
- [ ] Divide and conquer (see 17)
- [ ] Backtracking (see 3.1)
- [ ] Recursion tree
- [ ] Memoization (see 16)

## 3.1 Backtracking

- [ ] Choose → explore → un-choose template
- [ ] Subsets
- [ ] Permutations
- [ ] Combinations / combination sum
- [ ] Handling duplicates (sort + skip)
- [ ] Pruning
- [ ] Constraint problems (N-Queens, Sudoku)
- [ ] Grid backtracking (word search)

---

# 4. Trees

## 4.1 Binary Trees

- [ ] Tree terminology
- [ ] Root
- [ ] Parent
- [ ] Child
- [ ] Leaf
- [ ] Height
- [ ] Depth
- [ ] Subtree
- [ ] Binary tree
- [ ] Full binary tree
- [ ] Complete binary tree
- [ ] Perfect binary tree
- [ ] Balanced tree
- [ ] Degenerate tree

## 4.2 Tree Traversal

- [ ] DFS
  - [ ] Preorder
  - [ ] Inorder
  - [ ] Postorder
- [ ] BFS
  - [ ] Level-order traversal

## 4.3 Binary Tree Techniques

- [ ] Iterative traversals (explicit stack)
- [ ] Height, diameter, balance check (post-order)
- [ ] Path problems (root-to-leaf, path sum)
- [ ] Lowest common ancestor
- [ ] Level-order variants (zigzag, side view)
- [ ] Build tree from traversals
- [ ] Serialize / deserialize
- [ ] Structural comparison (same tree, symmetric, invert, subtree of another tree)
- [ ] Views and rewiring (vertical / boundary order, flatten to list, next-right pointers, nodes at distance K) *(optional)*

---

# 5. Binary Search Tree (BST)

- [ ] What problem does BST solve?
- [ ] BST property
- [ ] Inorder traversal yields sorted order
- [ ] Search
- [ ] Insert
- [ ] Delete
- [ ] Minimum/maximum
- [ ] Successor/predecessor
- [ ] Validate BST (range bounds)
- [ ] K-th smallest element (inorder with a counter)
- [ ] Complexity
- [ ] Balanced vs unbalanced BST
- [ ] Degenerate BST
- [ ] BST vs hash table
- [ ] When to use BST

---

# 6. Balanced Trees

- [ ] Why balancing is necessary
- [ ] AVL trees
- [ ] Rotations
- [ ] Left rotation
- [ ] Right rotation
- [ ] Red-black trees
- [ ] Red-black tree properties
- [ ] Why red-black trees remain approximately balanced
- [ ] AVL vs red-black tree
- [ ] Where balanced trees are used
- [ ] B-tree / B+ tree (why database indexes use them) *(optional)*
- [ ] Skip list (behind Redis sorted sets) *(optional)*

---

# 7. Heaps / Priority Queues

- [ ] Heap concept
- [ ] Min heap
- [ ] Max heap
- [ ] Complete binary tree
- [ ] Heap representation using array
- [ ] Parent/child indexing
- [ ] Insert
- [ ] Extract min/max
- [ ] Sift-up / sift-down
- [ ] Build heap in O(n) (`heapify`)
- [ ] Heap sort
- [ ] Priority queue
- [ ] Top-K elements
- [ ] K-way merge (merge k sorted lists)
- [ ] Two heaps (running median)
- [ ] Complexity
- [ ] Heap vs BST
- [ ] Real-world applications

---

# 8. Tries

- [ ] What is a trie?
- [ ] Trie structure
- [ ] Insert
- [ ] Search
- [ ] Delete
- [ ] Prefix search
- [ ] Wildcard search (`.` matches any letter: DFS over children)
- [ ] Trie + grid backtracking (word search II)
- [ ] Complexity
- [ ] Trie vs hash table
- [ ] Autocomplete
- [ ] Dictionary lookup
- [ ] Search suggestions

---

# 9. Graphs

## 9.1 Graph Fundamentals

- [ ] What is a graph?
- [ ] Vertices
- [ ] Edges
- [ ] In-degree / out-degree
- [ ] Directed graph
- [ ] Undirected graph
- [ ] Weighted graph
- [ ] Unweighted graph
- [ ] Cyclic graph
- [ ] Acyclic graph
- [ ] Connected graph
- [ ] Disconnected graph
- [ ] DAG
- [ ] Tree as a graph (connected, acyclic, n−1 edges)
- [ ] Implicit graphs (grids, state graphs)

## 9.2 Graph Representation

- [ ] Adjacency matrix
- [ ] Adjacency list
- [ ] Edge list
- [ ] Trade-offs between representations

---

# 10. Graph Algorithms

## 10.1 DFS

- [ ] Recursive DFS
- [ ] Iterative DFS
- [ ] Cycle detection: undirected (parent check) vs directed (three-color)
- [ ] Connected components
- [ ] Path finding
- [ ] Grid traversal (flood fill, islands)
- [ ] Clone a graph (old → new node map)
- [ ] Bipartite check (two-coloring) *(optional)*

## 10.2 BFS

- [ ] BFS
- [ ] BFS using queue
- [ ] Shortest path in unweighted graphs
- [ ] Multi-source BFS
- [ ] BFS over states (word ladder, minimum moves)

## 10.3 Topological Sort

- [ ] What is topological ordering?
- [ ] Kahn's algorithm
- [ ] DFS-based topological sort
- [ ] Detecting cycles
- [ ] Dependency resolution

## 10.4 Union-Find

- [ ] Disjoint Set Union
- [ ] Find
- [ ] Union
- [ ] Path compression
- [ ] Union by rank
- [ ] Union by size
- [ ] Applications

## 10.5 Minimum Spanning Tree

- [ ] Minimum spanning trees
- [ ] Kruskal (sorted edges + union-find)
- [ ] Prim (heap-based)

---

# 11. Shortest Path Algorithms

- [ ] Dijkstra
- [ ] Why Dijkstra works
- [ ] Limitations of Dijkstra
- [ ] Bellman-Ford
- [ ] Negative edges
- [ ] Negative cycles
- [ ] Floyd-Warshall
- [ ] A* *(optional)*
- [ ] Path reconstruction (parent pointers)
- [ ] Compare shortest-path algorithms
- [ ] Choosing the appropriate algorithm
- [ ] Shortest path in a DAG *(optional)*
- [ ] 0-1 BFS *(optional)*
- [ ] Shortest path with a hop limit or a minimax cost (K stops, minimum effort path) *(optional)*

---

# 12. Sorting

- [ ] Why sorting is useful
- [ ] Stability
- [ ] In-place sorting
- [ ] Comparison-based sorting
- [ ] Bubble sort
- [ ] Selection sort
- [ ] Insertion sort
- [ ] Merge sort
- [ ] Quick sort
- [ ] Partition schemes (Lomuto, Hoare, three-way / Dutch flag)
- [ ] Quickselect (Kth largest)
- [ ] Heap sort
- [ ] Counting sort
- [ ] Radix sort
- [ ] Bucket sort
- [ ] Lower bound for comparison sorting
- [ ] Custom comparators / multi-key sorting
- [ ] Sorting algorithm trade-offs
- [ ] External merge sort (data larger than memory) *(optional)*

---

# 13. Searching

- [ ] Linear search
- [ ] Binary search
- [ ] Binary search requirements
- [ ] Loop invariants / boundary templates
- [ ] Binary search variations
- [ ] Lower / upper bound (first ≥ x, first > x)
- [ ] Rotated sorted arrays
- [ ] Peak element / bitonic array (binary search without sorted input)
- [ ] Search in a sorted 2D matrix
- [ ] Binary search on answer (monotonic predicate)
- [ ] Median of two sorted arrays (binary search on the partition) *(optional)*

---

# 14. Algorithmic Problem-Solving Patterns

- [ ] Problem-solving process (clarify → brute force → optimize → test edge cases)
- [ ] Two pointers (opposite ends vs same direction)
- [ ] Sliding window (fixed vs variable size)
- [ ] Window with a frequency map (minimum window substring, anagrams; longest vs shortest window)
- [ ] Counting windows: exactly(K) = atMost(K) − atMost(K − 1)
- [ ] Fast/slow pointers
- [ ] Prefix sum
- [ ] Prefix sum + hash map (subarray sum = K)
- [ ] Difference array
- [ ] Hashing
- [ ] Binary search
- [ ] Sorting + greedy
- [ ] Intervals (overlap test, merge, insert)
- [ ] Meeting rooms / sweep line
- [ ] Recursion
- [ ] Backtracking
- [ ] Divide and conquer
- [ ] BFS
- [ ] DFS
- [ ] Topological sort
- [ ] Union-Find
- [ ] Heap / priority queue
- [ ] Monotonic stack
- [ ] Monotonic queue / deque (sliding window maximum)
- [ ] Data-structure design (LRU/LFU, O(1) random set, iterators)
- [ ] Simulation / implementation problems (follow the rules exactly: spiral order, game of life, text justification)
- [ ] Cyclic sort (values in 1..n) *(optional)*

---

# 15. Greedy Algorithms

- [ ] What is a greedy algorithm?
- [ ] Local vs global optimum
- [ ] Greedy choice property
- [ ] Optimal substructure
- [ ] When greedy works
- [ ] When greedy fails
- [ ] Activity selection
- [ ] Interval problems
- [ ] Scheduling
- [ ] Greedy on arrays (jump game: furthest reach; gas station; candy: two passes; partition labels)
- [ ] Huffman coding
- [ ] Minimum spanning tree (see 10.5)
- [ ] Exchange argument (proving greedy) *(optional)*

---

# 16. Dynamic Programming

- [ ] What is dynamic programming?
- [ ] Overlapping subproblems
- [ ] Optimal substructure
- [ ] State
- [ ] Transition
- [ ] Base case
- [ ] Top-down DP (memoization)
- [ ] Bottom-up DP (tabulation)
- [ ] 1D DP
- [ ] 2D DP
- [ ] Knapsack (0/1 vs unbounded; coin change)
- [ ] Subset sum
- [ ] Longest Common Subsequence
- [ ] Longest Increasing Subsequence
- [ ] Edit distance
- [ ] Grid DP
- [ ] State-machine DP (house robber, stock trading)
- [ ] String DP (palindromic substrings / subsequences)
- [ ] Partition DP (word break)
- [ ] Counting DP (number of ways: decode ways, coin change II, target sum)
- [ ] Space optimization (rolling array)
- [ ] LIS in O(n log n) *(optional)*
- [ ] Interval DP *(optional)*
- [ ] Tree DP *(optional)*
- [ ] Bitmask DP *(optional)*
- [ ] Reconstructing the solution from the table (parent pointers) *(optional)*

---

# 17. Divide and Conquer

- [ ] Divide
- [ ] Conquer
- [ ] Combine
- [ ] Recurrence
- [ ] Merge sort
- [ ] Quick sort
- [ ] Binary search
- [ ] Divide and conquer beyond sorting (sort a linked list, sorted array → balanced BST)
- [ ] Complexity analysis
- [ ] When divide and conquer is useful
- [ ] Counting inversions (merge-sort based) *(optional)*

---

# 18. Advanced DSA Topics

> Second pass: lowest priority for interviews at this level, except the Bloom filter, which system design reuses.

- [ ] Bloom filter (see 46)
- [ ] Segment trees *(optional)*
- [ ] Fenwick trees / Binary Indexed Trees *(optional)*
- [ ] Sparse tables *(optional)*
- [ ] Strongly connected components *(optional)*
- [ ] Kosaraju / Tarjan's algorithm *(optional)*
- [ ] Bridges and articulation points *(optional)*
- [ ] Z-algorithm (advanced string matching) *(optional)*
- [ ] Eulerian path / Hierholzer (reconstruct itinerary) *(optional)*

---

# 19. Object-Oriented Programming

- [ ] Classes
- [ ] Objects
- [ ] Encapsulation
- [ ] Abstraction
- [ ] Inheritance
- [ ] Polymorphism
- [ ] Overriding vs overloading
- [ ] Composition
- [ ] Aggregation
- [ ] Association
- [ ] Dependency (uses-a)
- [ ] Interfaces
- [ ] Abstract classes
- [ ] Coupling
- [ ] Cohesion
- [ ] Composition vs inheritance
- [ ] Dependency injection
- [ ] Identity vs equality vs hashing
- [ ] Immutability (value objects)

## 19.1 OOP in Python

- [ ] Data model / dunder methods (`__repr__`, `__eq__`, `__hash__`, `__lt__`, `__iter__`)
- [ ] `@property`, `_private` convention, name mangling (`__x`)
- [ ] `@classmethod` / `@staticmethod`
- [ ] `abc.ABC` + `@abstractmethod` vs `typing.Protocol` (nominal vs structural typing); duck typing
- [ ] Multiple inheritance, MRO, `super()`, mixins
- [ ] `@dataclass` (`frozen`, `slots`, `kw_only`, `order`); `field(default_factory=...)`
- [ ] Dataclass validation and copies (`__post_init__`, `InitVar`, `dataclasses.replace`, `asdict`)
- [ ] Object creation and layout (`__new__` vs `__init__`, `__slots__`)
- [ ] `enum` (`Enum`, `StrEnum`, `Flag`, `auto`)
- [ ] Type hints (generics, `Self`, `@override`, `Literal`; mypy / pyright)
- [ ] Mutable default arguments and shared class attributes
- [ ] Custom exceptions and context managers
- [ ] `match` / `case` and `functools.singledispatch` *(optional)*
- [ ] Descriptors (`__get__` / `__set__`), `__getattr__` vs `__getattribute__`, metaclasses / `__init_subclass__` *(optional)*

---

# 20. SOLID Principles

- [ ] Single Responsibility Principle
- [ ] Open/Closed Principle
- [ ] Liskov Substitution Principle
- [ ] Interface Segregation Principle
- [ ] Dependency Inversion Principle

For every principle understand:

- [ ] What is it?
- [ ] Why does it exist?
- [ ] What problem does it solve?
- [ ] What happens when we violate it?
- [ ] When should we apply it?
- [ ] When should we NOT over-apply it?

## 20.1 Design Principles Beyond SOLID

- [ ] DRY
- [ ] KISS
- [ ] YAGNI
- [ ] Separation of concerns
- [ ] Law of Demeter
- [ ] Program to an interface, not an implementation
- [ ] Dependency inversion vs dependency injection vs inversion of control
- [ ] GRASP (Information Expert, Creator, Controller) *(optional)*
- [ ] Code smells and refactoring toward patterns *(optional)*

---

# 21. Design Patterns

## 21.1 Creational Patterns

- [ ] Simple Factory (common idiom, not a GoF pattern)
- [ ] Factory Method
- [ ] Abstract Factory
- [ ] Builder
- [ ] Singleton
- [ ] Prototype

## 21.2 Structural Patterns

- [ ] Adapter
- [ ] Decorator
- [ ] Facade
- [ ] Proxy
- [ ] Composite
- [ ] Bridge
- [ ] Flyweight *(optional)*

## 21.3 Behavioral Patterns

- [ ] Strategy
- [ ] Observer
- [ ] Command
- [ ] State
- [ ] Template Method
- [ ] Chain of Responsibility
- [ ] Iterator
- [ ] Mediator
- [ ] Memento (undo/redo; pairs with Command) *(optional)*
- [ ] Visitor *(optional)*
- [ ] Interpreter (awareness only) *(optional)*

## 21.4 Pattern Comparisons & Non-GoF Patterns

- [ ] Repository (in-memory stores in machine coding)
- [ ] Look-alike patterns compared (Strategy vs State; Adapter vs Decorator vs Proxy vs Facade; Factory Method vs Abstract Factory; Template Method vs Strategy)
- [ ] Layered structure: controller / service layer / repository; DTO vs entity (where business logic lives)
- [ ] Null Object *(optional)*
- [ ] Pub/Sub (event bus) vs Observer *(optional)*
- [ ] Specification (composable and / or / not predicates) *(optional)*
- [ ] Unit of Work, ports-and-adapters (hexagonal), MVC *(optional)*

## 21.5 Patterns in Python

- [ ] Strategy / Command as first-class functions, closures, `functools.partial`
- [ ] Iterator as `__iter__` / generators
- [ ] Decorator pattern vs `@decorator` syntax (different things)
- [ ] Singleton as a module-level instance; `__new__` variant; lock-guarded initialization
- [ ] Factory as class-as-callable, `@classmethod` constructors, registry dict
- [ ] Builder / Prototype / Proxy shortcuts (keyword arguments, `copy.deepcopy`, `__getattr__`) *(optional)*

## 21.6 Per-Pattern Checklist

For every pattern understand:

- [ ] Problem it solves
- [ ] Why the pattern exists
- [ ] Structure
- [ ] Implementation
- [ ] Pythonic equivalent
- [ ] Advantages
- [ ] Disadvantages
- [ ] When to use
- [ ] When NOT to use
- [ ] Alternatives

---

# 22. Low-Level Design (LLD)

## 22.1 Design Process

- [ ] Requirements gathering
- [ ] Scope, actors and use cases
- [ ] Identify entities
- [ ] Entities vs value objects vs services
- [ ] Identify responsibilities
- [ ] Identify relationships
- [ ] Public API / method signatures first
- [ ] Apply the OOP toolkit: interfaces, abstraction, composition, dependency injection (see 19)
- [ ] Data-structure choice per operation
- [ ] Extensibility
- [ ] Maintainability
- [ ] Testability
- [ ] Error handling
- [ ] End-to-end use-case walkthrough
- [ ] DB schema and API for the same design *(optional)*

## 22.2 UML

- [ ] Class diagrams (visibility, multiplicity, relationship arrows)
- [ ] Sequence diagrams
- [ ] State machine diagrams (states, transitions, guards)
- [ ] Use-case and activity diagrams *(optional)*

## 22.3 Machine Coding Round

- [ ] 90-minute time budget (clarify, model, core flow, extensions, demo)
- [ ] Other formats: 35–45 minute OOD round (requirements → entities → class design → partial code → extensibility); follow-up changes; code review of your design
- [ ] Package layout (models / services / in-memory repositories / strategies / exceptions / `main.py`)
- [ ] Driver `main` / command-input parser
- [ ] Evaluation criteria (runs, modular, extensible, readable, handles edge cases)
- [ ] Standard-library fluency (`collections`, `heapq`, `bisect`, `itertools`, `datetime`, `uuid`, `decimal`)
- [ ] Unit tests for core logic (`pytest`, fakes, injectable clock)
- [ ] Test doubles: fake vs stub vs mock
- [ ] Readable-code habits (naming, small functions, no magic numbers) *(optional)*

## 22.4 Concurrency in LLD

> Do 23.1–23.2 and 23.5 first.

- [ ] Concurrency considerations (which state is shared?)
- [ ] Thread safety
- [ ] Check-then-act and read-modify-write races
- [ ] Coarse vs fine-grained (per-key) locking
- [ ] Lock ordering and timeouts (avoiding deadlock)
- [ ] `threading` primitives (`Lock`, `RLock`, `Condition`, `Semaphore`, `Event`)
- [ ] Producer–consumer with `queue.Queue`
- [ ] Resource pooling (connection / object pool; build-your-own thread pool with `queue.Queue` or `Semaphore`)
- [ ] What the GIL does and does not guarantee; free-threaded CPython (see 23.5)
- [ ] Optimistic (version check) vs pessimistic locking in code *(optional)*
- [ ] `asyncio` in LLD (`TaskGroup`, `asyncio.Lock`) *(optional)*
- [ ] Thread confinement (`threading.local`, `contextvars`) *(optional)*
- [ ] Thread-signalling drills (print in order, alternate odd / even, FizzBuzz multithreaded) *(optional)*

## 22.5 LLD Practice Problems

- [ ] Parking lot
- [ ] Elevator
- [ ] Library management
- [ ] ATM
- [ ] Vending machine
- [ ] Chess
- [ ] Tic-tac-toe
- [ ] Snake and Ladder
- [ ] Ride-sharing
- [ ] Notification system
- [ ] Logger
- [ ] Rate limiter
- [ ] Splitwise (expense sharing)
- [ ] LRU cache (pluggable eviction, TTL)
- [ ] In-memory key-value store (transactions, TTL)
- [ ] Movie ticket booking (seat locking)
- [ ] Pub/Sub / in-memory message queue
- [ ] Online shopping (cart, inventory, order state machine, stock reservation)
- [ ] Car rental / hotel booking (date-range availability, pricing, cancellation)
- [ ] Bounded blocking queue *(optional)*
- [ ] Task / job scheduler *(optional)*
- [ ] Meeting-room scheduler *(optional)*
- [ ] In-memory file system / file search *(optional)*
- [ ] Text editor with undo/redo *(optional)*
- [ ] Digital wallet (transfers, lock ordering, transaction history) *(optional)*
- [ ] Stack Overflow (posts, votes, reputation) *(optional)*
- [ ] Task board (Trello / Jira) *(optional)*
- [ ] Stock exchange / limit order book (price-time priority) *(optional)*
- [ ] Locker system (size-fit allocation, expiring pickup codes) *(optional)*
- [ ] Thread pool / connection pool *(optional)*

---

# 23. Operating Systems

## 23.1 Processes & Threads

- [ ] What is a process?
- [ ] Process lifecycle
- [ ] Process states
- [ ] Process creation and signals (fork / exec / wait, zombie vs orphan, SIGTERM vs SIGKILL, graceful shutdown)
- [ ] Process vs thread
- [ ] User threads vs kernel threads
- [ ] Context switching
- [ ] CPU scheduling
- [ ] Scheduling algorithms
- [ ] CPU-bound vs I/O-bound workloads
- [ ] Thread pools
- [ ] Inter-process communication (pipes, sockets, shared memory, signals)

## 23.2 Concurrency

- [ ] Concurrency
- [ ] Parallelism
- [ ] Race conditions
- [ ] Critical sections
- [ ] Mutex
- [ ] Semaphore
- [ ] Monitor
- [ ] Condition variables
- [ ] Atomic operations
- [ ] Producer-consumer (bounded buffer) problem
- [ ] Blocking queue
- [ ] Deadlocks
- [ ] Deadlock conditions
- [ ] Deadlock prevention
- [ ] Deadlock avoidance
- [ ] Livelock and starvation *(optional)*
- [ ] Read-write locks *(optional)*
- [ ] Compare-and-swap / lock-free basics *(optional)*

## 23.3 Memory

- [ ] Stack
- [ ] Heap
- [ ] Virtual memory
- [ ] Paging
- [ ] Page tables
- [ ] Page faults
- [ ] Swapping, page replacement (FIFO, LRU, clock) and thrashing
- [ ] Memory allocation
- [ ] Memory fragmentation
- [ ] Garbage collection basics
- [ ] CPython memory: reference counting + cyclic GC
- [ ] Copy-on-write (fork, Redis snapshots) *(optional)*
- [ ] Memory-mapped files (mmap) *(optional)*
- [ ] TLB; paging vs segmentation *(optional)*

## 23.4 OS Fundamentals

- [ ] System calls
- [ ] User space
- [ ] Kernel space
- [ ] File systems
- [ ] File descriptors
- [ ] Blocking vs non-blocking I/O; synchronous vs asynchronous I/O
- [ ] I/O multiplexing (select, poll, epoll)
- [ ] Event loop / reactor; thread-per-request vs event-driven servers (C10K)
- [ ] Buffered I/O, page cache and fsync
- [ ] Sequential vs random I/O; HDD vs SSD
- [ ] Interrupts
- [ ] Zero-copy (sendfile) *(optional)*
- [ ] Inodes, hard vs symbolic links, journaling *(optional)*

## 23.5 Python Concurrency Model

- [ ] GIL: what it serializes and what it does not
- [ ] `threading` vs `multiprocessing` vs `asyncio` (by workload type)
- [ ] `asyncio`: event loop, coroutines, `async` / `await`
- [ ] `concurrent.futures` thread and process pools
- [ ] Free-threaded CPython (PEP 703; officially supported since 3.14, not the default build)

---

# 24. Computer Networking Fundamentals

## 24.1 Network Basics

- [ ] IP addresses
- [ ] IPv4
- [ ] IPv6
- [ ] MAC addresses
- [ ] Ports
- [ ] Sockets (listen, accept, connect)
- [ ] OSI model
- [ ] TCP/IP model
- [ ] What happens when you type a URL (end to end)
- [ ] CIDR, private vs public IPs, NAT *(optional)*
- [ ] ARP, DHCP, ICMP (ping / traceroute); BGP by name *(optional)*
- [ ] VPC and subnets, firewalls / security groups, VPN *(optional)*

## 24.2 TCP / UDP

- [ ] TCP
- [ ] UDP
- [ ] TCP handshake
- [ ] Connection termination
- [ ] Reliability
- [ ] Flow control
- [ ] Congestion control
- [ ] Head-of-line blocking
- [ ] TCP vs UDP
- [ ] When to use TCP
- [ ] When to use UDP

## 24.3 HTTP

- [ ] HTTP
- [ ] HTTP request
- [ ] HTTP response
- [ ] HTTP methods
- [ ] Safe and idempotent methods
- [ ] HTTP status codes
- [ ] Redirects (301 / 308 permanent vs 302 / 307 temporary; `Location` header)
- [ ] Headers
- [ ] Common headers (`Content-Type`, `Accept`, `Authorization`, `Content-Encoding`: gzip / br, `X-Forwarded-For`)
- [ ] Cookies
- [ ] Cookie attributes (`Secure`, `HttpOnly`, `SameSite`) and the same-origin policy
- [ ] Sessions (HTTP is stateless; server-side session stores)
- [ ] HTTP caching (Cache-Control, ETag, conditional requests / 304)
- [ ] HTTP/1.1
- [ ] HTTP/2 (multiplexing, header compression)
- [ ] HTTP/3 (QUIC over UDP)
- [ ] HTTPS
- [ ] TLS
- [ ] TLS handshake, certificates and certificate authorities
- [ ] Keep-alive
- [ ] Connection pooling

## 24.4 DNS

- [ ] What DNS does
- [ ] DNS resolution
- [ ] DNS records
- [ ] DNS caching
- [ ] Recursive resolver (recursive vs iterative queries)
- [ ] Authoritative DNS
- [ ] DNS load balancing
- [ ] GeoDNS and anycast *(optional)*

---

# 25. Web Architecture Fundamentals

## 25.1 API Styles

- [ ] Client-server architecture
- [ ] Browser-server communication
- [ ] REST
- [ ] REST API design (resource naming, status codes, error format)
- [ ] RPC
- [ ] gRPC
- [ ] API versioning
- [ ] Pagination (offset vs cursor / keyset)
- [ ] Idempotency and idempotency keys
- [ ] Webhooks (retries, signature verification, idempotent receiver)
- [ ] GraphQL *(optional)*
- [ ] Serialization formats (JSON, Protobuf, Avro) and backward compatibility *(optional)*

## 25.2 Real-Time Communication

- [ ] WebSockets
- [ ] Long polling
- [ ] Server-Sent Events
- [ ] Scaling real-time connections (see 50)
- [ ] WebRTC (signalling server, STUN / TURN; peer-to-peer media) *(optional)*

## 25.3 Cross-Cutting & Edge

- [ ] Authentication
- [ ] Authorization
- [ ] JWT
- [ ] OAuth 2.0 and OpenID Connect
- [ ] Rate limiting (algorithms: see 44)
- [ ] CORS
- [ ] Reverse proxy
- [ ] API gateway
- [ ] WSGI vs ASGI; Gunicorn / Uvicorn worker models *(optional)*

---

# 26. Databases

## 26.1 Relational Databases

- [ ] Tables
- [ ] Rows
- [ ] Columns
- [ ] Primary keys
- [ ] Primary key choice (auto-increment vs UUID; see 45)
- [ ] Foreign keys
- [ ] Constraints
- [ ] Data modeling (entities, relationships, cardinality)
- [ ] Normalization
- [ ] Denormalization
- [ ] SQL
- [ ] Joins (inner, left / right / full outer, cross, self)
- [ ] Aggregation (GROUP BY, HAVING)
- [ ] Subqueries, CTEs, window functions (top-N per group, running totals)
- [ ] NULL semantics (three-valued logic, `IS NULL`, NULLs in joins and aggregates)
- [ ] Schema migrations (see 53)
- [ ] Views vs materialized views; upsert (`INSERT ... ON CONFLICT`) *(optional)*

## 26.2 Indexes

- [ ] Why indexes exist
- [ ] B-tree / B+ tree indexes
- [ ] Hash indexes
- [ ] Clustered vs secondary (non-clustered) indexes
- [ ] Composite indexes
- [ ] Leftmost-prefix rule for composite indexes
- [ ] Covering indexes
- [ ] Index selectivity
- [ ] Why an index is not used (function or cast on the column, leading wildcard, low selectivity, stale statistics)
- [ ] Column order in a composite index (equality before range); `ORDER BY` + `LIMIT` served from an index
- [ ] Full-text / inverted indexes (see 47)
- [ ] Geospatial indexes (see 48)
- [ ] Index trade-offs
- [ ] Partial and expression indexes *(optional)*

## 26.3 Transactions

- [ ] Transactions
- [ ] ACID
  - [ ] Atomicity
  - [ ] Consistency
  - [ ] Isolation
  - [ ] Durability
- [ ] Isolation levels
- [ ] Dirty reads
- [ ] Non-repeatable reads
- [ ] Phantom reads
- [ ] Lost updates and write skew
- [ ] The four levels (Read Uncommitted, Read Committed, Repeatable Read, Serializable): which anomaly each prevents; defaults (PostgreSQL: Read Committed; MySQL InnoDB: Repeatable Read)
- [ ] MVCC and snapshot isolation
- [ ] Lock types (shared vs exclusive, row vs table; `SELECT ... FOR UPDATE`)
- [ ] Database deadlocks (detection, retry)
- [ ] Optimistic locking
- [ ] Pessimistic locking
- [ ] Transactions across databases or services: 2PC (see 27), Saga (see 38), transactional outbox (see 40)
- [ ] ACID consistency vs CAP consistency *(optional)*
- [ ] Serializable in practice: two-phase locking (2PL, not 2PC) vs serializable snapshot isolation (SSI); retry on serialization failure *(optional)*
- [ ] MVCC cleanup (dead row versions, VACUUM, bloat, long-running transactions) *(optional)*
- [ ] `FOR UPDATE SKIP LOCKED` / `NOWAIT` and advisory locks (a table as a job queue: see 51) *(optional)*

## 26.4 Storage Engine Internals

- [ ] Write-ahead log (WAL), checkpoints, crash recovery
- [ ] B-tree vs LSM-tree storage engines
- [ ] LSM internals (memtable, SSTables, compaction; Bloom filters on reads) *(optional)*
- [ ] Pages and buffer pool *(optional)*

## 26.5 Query Performance

- [ ] Query execution
- [ ] Query planner
- [ ] Full table scan
- [ ] Index scan
- [ ] EXPLAIN / reading a query plan
- [ ] N+1 query problem
- [ ] Database connection pooling
- [ ] Join algorithms (nested loop, hash, merge) *(optional)*

---

# 27. Database Scaling

- [ ] Vertical scaling
- [ ] Horizontal scaling
- [ ] Replication
- [ ] Primary/replica architecture
- [ ] Replication topologies (single-leader, multi-leader, leaderless)
- [ ] Synchronous replication
- [ ] Asynchronous replication
- [ ] Replication lag
- [ ] Replication-lag anomalies and fixes (read-your-writes: see 35; monotonic reads; read from the primary after your own write)
- [ ] Read replicas
- [ ] Failover and replica promotion (split-brain: see 35)
- [ ] Database partitioning (vertical vs horizontal)
- [ ] Sharding (horizontal partitioning across nodes)
- [ ] Partitioning strategies (range, hash, directory-based)
- [ ] Shard key
- [ ] Consistent hashing
- [ ] Virtual nodes
- [ ] Hot partitions
- [ ] Rebalancing
- [ ] Cross-shard queries and joins (scatter-gather)
- [ ] Secondary indexes on sharded data (local vs global index, lookup table); routing a request to its shard
- [ ] Distributed transactions
- [ ] Two-phase commit (2PC) and its drawbacks
- [ ] CAP theorem applied to datastore choice (CP vs AP; see 35)
- [ ] Write conflict resolution (last-write-wins, version vectors, CRDTs) *(optional)*
- [ ] Leaderless replication details (quorum reads/writes, read repair, hinted handoff) *(optional)*
- [ ] Anti-entropy with Merkle trees; sloppy quorum *(optional)*
- [ ] Three-phase commit (3PC) and XA, by name *(optional)*
- [ ] Replication mechanics: WAL (physical) vs logical / binlog replication; bootstrapping a new replica *(optional)*

---

# 28. NoSQL & Specialized Data Stores

- [ ] Why NoSQL exists
- [ ] Key-value databases
- [ ] Document databases
- [ ] Wide-column databases
- [ ] Graph databases
- [ ] NoSQL trade-offs
- [ ] Schema flexibility
- [ ] Horizontal scaling
- [ ] Eventual consistency
- [ ] ACID vs BASE
- [ ] Access-pattern-driven data modeling (partition key + sort key)
- [ ] Choosing SQL vs NoSQL
- [ ] Store landscape: PostgreSQL / MySQL (relational), DynamoDB (key-value), Cassandra (wide-column), MongoDB (document): when to pick each
- [ ] Search engines (Elasticsearch-style; see 47)
- [ ] OLTP vs OLAP; row vs columnar storage
- [ ] Time-series databases *(optional)*
- [ ] Vector databases (ANN search) *(optional)*
- [ ] Distributed SQL / NewSQL (Spanner, CockroachDB) *(optional)*
- [ ] DynamoDB / Cassandra specifics: conditional writes, tunable consistency, global vs local secondary indexes *(optional)*

---

# 29. Caching

- [ ] Why caching exists
- [ ] Caching layers (browser, CDN, reverse proxy, in-process, distributed)
- [ ] Cache hit
- [ ] Cache miss
- [ ] Cache hit ratio
- [ ] Cache-aside
- [ ] Read-through cache
- [ ] Write-through cache
- [ ] Write-behind (write-back) cache
- [ ] Write-around cache
- [ ] TTL
- [ ] TTL jitter
- [ ] Cache eviction
- [ ] LRU (hash map + doubly linked list; see 1.4)
- [ ] LFU
- [ ] Cache invalidation
- [ ] Cache consistency
- [ ] Distributed caching (consistent hashing; see 27)
- [ ] Cache stampede (thundering herd)
- [ ] Stampede prevention (locking, request coalescing, stale-while-revalidate)
- [ ] Cache penetration
- [ ] Negative caching
- [ ] Cache avalanche
- [ ] Hot keys
- [ ] Cache–DB write race (delete vs update on write) *(optional)*
- [ ] Cache warming / cold start *(optional)*
- [ ] Refresh-ahead (early recomputation before expiry) *(optional)*

---

# 30. Redis

- [ ] Redis architecture
- [ ] Single-threaded event loop (why Redis is fast)
- [ ] Redis data structures
- [ ] Strings
- [ ] Lists
- [ ] Sets
- [ ] Sorted sets
- [ ] Hashes
- [ ] Streams
- [ ] HyperLogLog, Geospatial, Bitmaps
- [ ] TTL / key expiration and eviction policies (`maxmemory-policy`)
- [ ] Pub/Sub
- [ ] Pub/Sub (at-most-once) vs Streams (durable, consumer groups)
- [ ] Redis transactions
- [ ] Lua scripts and pipelining
- [ ] Persistence
  - [ ] RDB snapshots vs AOF
- [ ] Replication
- [ ] Redis Sentinel
- [ ] Redis Cluster
- [ ] Distributed locks
- [ ] Lock safety (`SET NX` + TTL, Redlock caveats, fencing tokens)
- [ ] Common patterns: session store, rate limiter, leaderboard, counters, queue
- [ ] Redis vs database
- [ ] Redis vs in-memory application cache
- [ ] Cluster hash slots and hash tags *(optional)*
- [ ] Redis vs Memcached *(optional)*
- [ ] Valkey fork (2024) and Redis licensing (source-available in 2024; AGPLv3 option since Redis 8, 2025); Redis 8 built-ins (JSON, search, vector sets) *(optional)*

---

# 31. Message Queues

- [ ] Why asynchronous processing?
- [ ] Synchronous vs asynchronous
- [ ] Queue
- [ ] Producer
- [ ] Consumer
- [ ] Broker
- [ ] Point-to-point queue vs publish/subscribe (fan-out)
- [ ] Competing consumers
- [ ] Message acknowledgment
- [ ] Retry
- [ ] Poison messages / max retry count
- [ ] Dead-letter queue
- [ ] Visibility timeout
- [ ] Message durability (persistence, replication)
- [ ] Ordering
- [ ] Delivery guarantees
  - [ ] At-most-once
  - [ ] At-least-once
  - [ ] Exactly-once processing (at-least-once + idempotency / dedup)
- [ ] Backpressure
- [ ] Delay queues / scheduled delivery *(optional)*
- [ ] Push vs pull consumers *(optional)*
- [ ] Broker landscape: SQS/SNS, RabbitMQ (exchanges, routing keys) *(optional)*
- [ ] Message priority, FIFO / message-group ordering, claim check (payload in object storage, pointer in the queue) *(optional)*

---

# 32. Kafka / Event Streaming

- [ ] Why Kafka?
- [ ] Event
- [ ] Producer
- [ ] Consumer
- [ ] Broker and cluster
- [ ] Topic
- [ ] Partition
- [ ] Partition key (per-partition ordering, hot partitions)
- [ ] Append-only commit log (segments)
- [ ] Offset
- [ ] Offset commits (auto vs manual)
- [ ] Consumer group
- [ ] Consumer group rebalancing
- [ ] Consumer lag
- [ ] Replication
- [ ] Leader/follower
- [ ] In-sync replicas (ISR), `acks`, `min.insync.replicas`
- [ ] Ordering
- [ ] Retention
- [ ] Replay
- [ ] Delivery semantics
- [ ] Kafka vs traditional queue
- [ ] Kafka scalability
- [ ] Kafka failure handling
- [ ] Why Kafka is fast (sequential I/O, page cache, zero-copy, batching) *(optional)*
- [ ] Log compaction *(optional)*
- [ ] Idempotent producer and transactions *(optional)*
- [ ] KRaft controller quorum (ZooKeeper removed in Kafka 4.0) *(optional)*
- [ ] Share groups / Queues for Kafka *(optional)*

---

# 33. Load Balancing

- [ ] Why load balancers exist
- [ ] Horizontal scaling
- [ ] Health checks
- [ ] Load balancing algorithms
  - [ ] Round robin
  - [ ] Weighted round robin
  - [ ] Least connections
  - [ ] IP hash
  - [ ] Consistent hashing *(optional)*
- [ ] L4 load balancing
- [ ] L7 load balancing
- [ ] Reverse proxy
- [ ] API gateway responsibilities (routing, auth, rate limiting, aggregation)
- [ ] TLS termination
- [ ] Sticky sessions
- [ ] Stateless services
- [ ] Balancing long-lived connections (WebSocket, gRPC)
- [ ] Load balancer high availability (active-passive, active-active, floating IP)
- [ ] Forward proxy vs reverse proxy *(optional)*
- [ ] Connection draining *(optional)*
- [ ] Global load balancing (GeoDNS, anycast) *(optional)*

---

# 34. CDN

- [ ] Why CDN exists
- [ ] Edge servers
- [ ] Points of presence (PoPs) and request routing
- [ ] Origin server
- [ ] Cache at edge
- [ ] CDN request flow
- [ ] Push vs pull CDN
- [ ] Cache-Control at the edge (`max-age`, `s-maxage`, `private`, `no-store`)
- [ ] TTL
- [ ] Cache invalidation
- [ ] Purge vs versioned URLs (cache busting)
- [ ] Static assets
- [ ] Dynamic content
- [ ] Signed URLs / signed cookies
- [ ] CDN vs reverse proxy
- [ ] CDN vs application cache
- [ ] CDN cache key (query strings, `Vary`) *(optional)*
- [ ] Edge compute; edge WAF / DDoS protection *(optional)*

---

# 35. Distributed Systems Fundamentals

- [ ] What is a distributed system?
- [ ] Why distribute systems?
- [ ] Horizontal scaling
- [ ] Fault tolerance
- [ ] Availability
- [ ] Reliability
- [ ] Scalability
- [ ] Consistency
- [ ] Partition tolerance
- [ ] CAP theorem
- [ ] PACELC
- [ ] Strong consistency
- [ ] Linearizability (what "strong consistency" means) vs serializability (an isolation level: see 26.3)
- [ ] Eventual consistency
- [ ] Causal consistency
- [ ] Read-after-write consistency
- [ ] Quorum (R + W > N)
- [ ] Leader/follower
- [ ] Leader election
- [ ] Heartbeats & failure detection
- [ ] Split-brain
- [ ] Replication
- [ ] Partitioning
- [ ] Consensus
- [ ] Coordination services (ZooKeeper / etcd)
- [ ] Distributed locks
- [ ] Clock/time problems (clock skew, no global clock)
- [ ] Network failures
- [ ] Partial failures
- [ ] Raft at concept level (leader election, log replication, majority commit); Paxos by name
- [ ] Leases & fencing tokens *(optional)*
- [ ] Lamport and vector clocks *(optional)*
- [ ] Gossip protocol *(optional)*
- [ ] Monotonic reads and consistent-prefix reads *(optional)*
- [ ] Hybrid logical clocks / TrueTime (Spanner) *(optional)*
- [ ] ZooKeeper mechanics (znodes, ephemeral nodes, watches) *(optional)*

---

# 36. Reliability & Fault Tolerance

- [ ] Single point of failure
- [ ] Redundancy
- [ ] Failover
- [ ] Active-passive vs active-active
- [ ] Replication
- [ ] Health checks
- [ ] Timeouts
- [ ] Retries
- [ ] Exponential backoff
- [ ] Jitter
- [ ] Circuit breaker
- [ ] Bulkhead pattern
- [ ] Backpressure
- [ ] Cascading failures
- [ ] Graceful degradation
- [ ] Idempotency (safe retries, request deduplication)
- [ ] Disaster recovery
- [ ] Backup and tested restore (recovery)
- [ ] RTO
- [ ] RPO
- [ ] Load shedding (reject or degrade low-priority requests under overload)
- [ ] Retry storms & retry budgets *(optional)*
- [ ] Fail-open vs fail-closed *(optional)*
- [ ] Timeout budgets / deadline propagation *(optional)*
- [ ] Chaos / fault-injection testing and load testing *(optional)*
- [ ] Data integrity: checksums, audit log, point-in-time recovery, reconciliation jobs *(optional)*

---

# 37. Scalability

- [ ] Vertical scaling
- [ ] Horizontal scaling
- [ ] Autoscaling
- [ ] Stateless architecture
- [ ] Stateful architecture
- [ ] Database scaling
- [ ] Cache scaling
- [ ] Queue-based scaling (load leveling)
- [ ] Read-heavy systems
- [ ] Write-heavy systems
- [ ] Compute-heavy systems
- [ ] Storage-heavy systems
- [ ] Bottleneck identification
- [ ] Capacity planning (estimation: see 56)
- [ ] Multi-tenancy (shared schema vs schema- or database-per-tenant; noisy neighbours, per-tenant quotas) *(optional)*

---

# 38. Microservices

- [ ] Monolith
- [ ] Modular monolith
- [ ] Microservices
- [ ] Why microservices?
- [ ] When NOT to use microservices
- [ ] Service boundaries
- [ ] Service discovery
- [ ] API gateway
- [ ] Inter-service communication
- [ ] Synchronous communication
- [ ] Asynchronous communication
- [ ] Data ownership
- [ ] Querying across services (API composition vs a CQRS read model; database per service)
- [ ] Distributed transactions
- [ ] Saga pattern (orchestration vs choreography, compensating transactions)
- [ ] TCC (try-confirm/cancel: reserve, then confirm or release) *(optional)*
- [ ] Event-driven architecture
- [ ] Service failure
- [ ] Observability
- [ ] Deployment complexity
- [ ] Migrating a live system without downtime (strangler fig, anti-corruption layer; dual-write → backfill → verify → cutover)
- [ ] Bounded contexts (DDD) *(optional)*
- [ ] Backend-for-frontend (BFF) *(optional)*
- [ ] Service mesh & sidecar *(optional)*

---

# 39. Service Discovery

- [ ] Why service discovery?
- [ ] Client-side discovery
- [ ] Server-side discovery
- [ ] Service registry
- [ ] Health checks
- [ ] DNS-based discovery
- [ ] Load balancing (client-side vs server-side)
- [ ] Failure handling (stale entries, TTL, deregistration)
- [ ] Registry in practice (Consul / etcd, Kubernetes DNS) *(optional)*

---

# 40. Event-Driven Architecture

- [ ] Events
- [ ] Event producers
- [ ] Event consumers
- [ ] Event brokers
- [ ] Pub/Sub
- [ ] Event streams
- [ ] Event ordering
- [ ] Event replay
- [ ] Eventual consistency
- [ ] Idempotent consumers
- [ ] Dead-letter queues
- [ ] Event schema evolution
- [ ] Dual-write problem & transactional outbox
- [ ] Transactional inbox (dedup table of processed message IDs) *(optional)*
- [ ] Change Data Capture (CDC)
- [ ] Event sourcing
- [ ] CQRS
- [ ] When event-driven architecture makes sense

---

# 41. Observability

- [ ] Logging
- [ ] Metrics
- [ ] Tracing
- [ ] Structured logging
- [ ] Correlation IDs
- [ ] Distributed tracing
- [ ] Latency (p50 / p95 / p99, tail latency)
- [ ] Throughput
- [ ] Error rate
- [ ] Saturation
- [ ] Health checks
- [ ] Alerting
- [ ] SLI
- [ ] SLO
- [ ] SLA
- [ ] Golden signals / RED / USE *(optional)*
- [ ] Metric types (counter, gauge, histogram) *(optional)*
- [ ] Centralized log aggregation *(optional)*
- [ ] Error budgets *(optional)*
- [ ] Incident response & postmortems *(optional)*
- [ ] Metrics pipeline: pull (scrape) vs push collection, label cardinality, downsampling and retention *(optional)*

---

# 42. Security Fundamentals

- [ ] Authentication
- [ ] Authorization
- [ ] RBAC / ABAC
- [ ] Session-based vs token-based auth
- [ ] Sessions
- [ ] JWT (structure, expiry, revocation)
- [ ] OAuth 2.0 (delegated authorization) + OpenID Connect (authentication)
- [ ] Access tokens
- [ ] Refresh tokens
- [ ] API keys
- [ ] Hashing vs encryption vs encoding
- [ ] Encryption
- [ ] Symmetric vs asymmetric encryption; digital signatures / HMAC
- [ ] Encryption at rest
- [ ] Encryption in transit
- [ ] TLS
- [ ] Password hashing (salting, bcrypt / Argon2)
- [ ] API security (input validation, request signing)
- [ ] Rate limiting
- [ ] Secrets management
- [ ] Least privilege
- [ ] Common web vulnerabilities (OWASP basics: SQL injection, XSS, CSRF, SSRF, broken access control)
- [ ] SSO *(optional)*
- [ ] mTLS (service-to-service) *(optional)*
- [ ] DDoS protection & WAF *(optional)*
- [ ] PII, privacy & data retention *(optional)*

---

# 43. Storage & File Systems

- [ ] Local / instance disk storage (ephemeral)
- [ ] Block storage
- [ ] File storage
- [ ] Object storage (S3-style)
- [ ] Object storage architecture (metadata service + data nodes)
- [ ] Buckets, keys, flat namespace, immutable objects
- [ ] Metadata in a database, bytes in object storage
- [ ] Multipart / resumable (chunked) upload
- [ ] Presigned URLs
- [ ] CDN in front of object storage
- [ ] Replication
- [ ] Durability
- [ ] Storage partitioning (object key design, prefix hot spots)
- [ ] Chunk hashing and deduplication (delta sync)
- [ ] Replication vs erasure coding *(optional)*
- [ ] Storage classes and lifecycle policies *(optional)*
- [ ] Strong read-after-write consistency (S3 since 2020) *(optional)*
- [ ] Distributed file systems (GFS / HDFS: metadata node, chunk servers) *(optional)*

---

# 44. Rate Limiting

- [ ] Why rate limit (abuse, fairness, cost)
- [ ] Token bucket
- [ ] Leaky bucket
- [ ] Fixed window counter
- [ ] Sliding window log / sliding window counter
- [ ] Limit keys (user, IP, API key) and placement (gateway vs service)
- [ ] Distributed rate limiting (Redis counters, atomic Lua)
- [ ] 429, `Retry-After`, rate-limit headers

---

# 45. Unique ID Generation

- [ ] ID requirements (unique, sortable, compact, unguessable)
- [ ] Auto-increment limits under sharding
- [ ] UUID v4 vs UUID v7 (time-ordered)
- [ ] Snowflake IDs (timestamp + machine ID + sequence)
- [ ] Clock skew in time-based IDs
- [ ] Random vs sequential keys (index locality)
- [ ] Counter range allocation (ticket server)
- [ ] Base62 short codes; hash collisions

---

# 46. Probabilistic Data Structures

- [ ] Bloom filter (false positives, no false negatives)
- [ ] Bloom filter uses (cache penetration, LSM reads, dedup)
- [ ] Accuracy vs memory trade-off
- [ ] HyperLogLog (unique counts) *(optional)*
- [ ] Count-Min Sketch (frequency estimation) *(optional)*
- [ ] Top-K / heavy hitters

---

# 47. Search & Indexing

- [ ] Why `LIKE '%term%'` doesn't scale
- [ ] Inverted index
- [ ] Tokenization and analyzers (stemming, stop words)
- [ ] Relevance ranking (TF-IDF, BM25)
- [ ] Elasticsearch / OpenSearch basics (index, shard, replica, segment)
- [ ] Keeping the index in sync with the primary DB (CDC, queue)
- [ ] Typeahead / autocomplete (trie, top-k per prefix)
- [ ] Fuzzy matching (edit distance, n-grams)
- [ ] Vector / semantic search (awareness) *(optional)*

---

# 48. Geospatial Indexing

- [ ] Why B-tree indexes fail for 2D proximity
- [ ] Geohash
- [ ] Quadtree
- [ ] Radius and k-nearest queries
- [ ] Cell-boundary problem (neighbor cells)
- [ ] Static places vs moving objects (frequent location updates)
- [ ] R-tree (PostGIS); S2 / H3 cells *(optional)*
- [ ] Redis GEO / Elasticsearch geo queries *(optional)*

---

# 49. Batch & Stream Processing

- [ ] Data warehouse vs data lake; ETL / ELT
- [ ] Batch processing (MapReduce model, Spark)
- [ ] Stream processing (Flink, Kafka Streams)
- [ ] Event time vs processing time
- [ ] Windowing (tumbling, sliding, session)
- [ ] Watermarks and late events
- [ ] Pre-aggregation / rollups / materialized views
- [ ] Lambda vs Kappa architecture *(optional)*
- [ ] Real-time OLAP stores (ClickHouse, Druid, Pinot) *(optional)*
- [ ] Stream-processor state and checkpointing (how Flink gets exactly-once); stream joins *(optional)*

---

# 50. Real-Time Delivery & Fan-out

- [ ] Choosing polling vs SSE vs WebSocket
- [ ] Stateful connection servers (user-to-server registry)
- [ ] Cross-server message routing (pub/sub)
- [ ] Heartbeats and presence
- [ ] Reconnect and catch-up (sequence numbers, cursors)
- [ ] Offline delivery and push notifications (APNs, FCM)
- [ ] Fan-out on write vs fan-out on read
- [ ] Hybrid fan-out for celebrity accounts
- [ ] Precomputed timeline / inbox cache
- [ ] OT vs CRDT (collaborative editing) *(optional)*

---

# 51. Background Jobs, Scheduling & Workflows

- [ ] Async request pattern (202 + job ID + status polling / webhook)
- [ ] Worker pools consuming a queue
- [ ] Job states, retries, idempotent jobs
- [ ] Leases and heartbeats (crashed-worker recovery)
- [ ] Cron and distributed cron (no double execution)
- [ ] Delayed jobs (run-at index, delay queue)
- [ ] Workflow orchestration / durable execution (Temporal, Step Functions)

---

# 52. Media Processing & Streaming

> Needed for the video-streaming case study.

- [ ] Upload → transcode → store → serve pipeline
- [ ] Transcoding (codecs, resolutions, bitrates)
- [ ] Video segmenting (chunks)
- [ ] Adaptive bitrate streaming (HLS, DASH) and manifests
- [ ] Parallel / DAG processing workers
- [ ] Thumbnails and image resizing (on upload vs on the fly)
- [ ] Range requests and segment caching on CDN

---

# 53. Deployment & Operations

- [ ] Virtual machines vs containers (namespaces, cgroups; Docker)
- [ ] Kubernetes basics (pod, deployment, service, ingress)
- [ ] Liveness vs readiness probes
- [ ] CI/CD pipeline
- [ ] Deploy vs release
- [ ] Rolling / blue-green / canary releases
- [ ] Recreate, shadow & A/B releases
- [ ] Feature flags
- [ ] Rollback & backward-compatible schema migrations
- [ ] Semantic versioning (MAJOR.MINOR.PATCH, 0.x) vs calendar versioning
- [ ] Version ranges (exact, tilde ~, caret ^)
- [ ] Lock files (reproducible installs)
- [ ] Git tags (lightweight vs annotated) vs releases
- [ ] Release stages (nightly, alpha, beta, RC, GA) & pre-release order
- [ ] LTS, deprecation & end of life (EOL)
- [ ] Serverless — when it fits
- [ ] Regions & availability zones
- [ ] Multi-AZ vs multi-region, geo-routing
- [ ] Externalized configuration (config store) *(optional)*

---

# 54. AI-Era Systems (Optional / Emerging)

> Awareness level. System-design rounds started including LLM-backed and agentic systems by 2026.

- [ ] LLM as a dependency: tokens, context window, latency, cost *(optional)*
- [ ] Token streaming (SSE) *(optional)*
- [ ] Embeddings & vector search (ANN, vector DB) *(optional)*
- [ ] RAG pipeline (chunk → embed → retrieve → generate) *(optional)*
- [ ] Model gateway: routing, fallback, token rate limits *(optional)*
- [ ] Prompt / semantic caching *(optional)*
- [ ] Inference serving: GPU batching, queueing, autoscaling *(optional)*
- [ ] Tool calling & agent loops *(optional)*
- [ ] Agent state, durable execution, human approval *(optional)*
- [ ] Guardrails: prompt injection, PII, output validation *(optional)*
- [ ] Evals & LLM observability *(optional)*

---

# 55. Common System Design Patterns

> Recurring problems and the standard way out. Where another section holds the detail, the bullet points to it.

- [ ] Scaling reads (index → replica → cache → CDN)
- [ ] Scaling writes (buffer in a queue, batch, shard)
- [ ] Real-time updates (polling → SSE → WebSocket + pub/sub; see 50)
- [ ] Feed generation (fan-out on write vs read; see 50)
- [ ] Contention / double-booking (optimistic lock, DB constraint, reservation with TTL)
- [ ] Long-running tasks (queue + workers + status; see 51)
- [ ] Multi-step workflows (saga, workflow engine; see 38 and 51)
- [ ] Large blobs (presigned URL, chunked / resumable upload; see 43)
- [ ] Proximity search (see 48)
- [ ] Full-text search (see 47)
- [ ] Counting and top-K at scale (see 46 and 49)
- [ ] High-write counters (sharded counters, splitting a hot key, batched or approximate counts)
- [ ] Deduplication / membership checks (Bloom filter; see 46)
- [ ] Payments correctness (double-entry ledger, idempotent requests, PSP / hosted payment page, reconciliation job)
- [ ] Time-series data (TSDB, downsampling) *(optional)*
- [ ] Crawling (URL frontier: politeness, priority, freshness; robots.txt; content-seen checksum) *(optional)*

---

# 56. Back-of-Envelope Estimation

- [ ] Powers of two and data units (KB → PB)
- [ ] Time shortcuts: 1 day ≈ 10⁵ seconds; 1M requests/day ≈ 12 QPS
- [ ] Load estimation (DAU → average QPS → peak QPS)
- [ ] Read/write ratio
- [ ] Storage estimation (per day / per year × replication factor)
- [ ] Bandwidth estimation
- [ ] Typical object sizes (row, text post, image, minute of video)
- [ ] Latency numbers: memory ~100 ns, SSD read ~100 µs, same-datacenter round trip ~0.5 ms, intercontinental round trip ~150 ms
- [ ] Availability nines (99.9% ≈ 8.8 h/year of downtime, 99.99% ≈ 53 min/year)
- [ ] Composite availability (in series: multiply the availabilities; in parallel: 1 − product of the unavailabilities)
- [ ] Single-node capacity rules of thumb (DB, cache, broker, app server)
- [ ] Does it fit on one machine? (when to shard)
- [ ] Estimate only the numbers that change a design decision

---

# 57. System Design Methodology

## 57.1 Interview Delivery (~45 minutes)

How a round is actually run. For 60 minutes, stretch the high-level design and the deep dives.

- [ ] Requirements (~5 min): top 3 functional, 3–5 quantified non-functional, what is out of scope
- [ ] Core entities (~2 min)
- [ ] API (~5 min): one endpoint per functional requirement
- [ ] High-level design (~15 min): the simplest WORKING design, one endpoint at a time
- [ ] Deep dives (~13 min): 2–3 picked from the non-functional requirements and bottlenecks
- [ ] Wrap-up (~5 min): trade-offs, failure modes, next steps
- [ ] Think aloud, state assumptions, check in with the interviewer
- [ ] How the round is assessed (problem navigation, solution design, technical excellence, communication) and what is expected at your level

```text
Requirements → Core Entities → API → High-Level Design → Deep Dives → Wrap-up
   ~5 min         ~2 min      ~5 min      ~15 min          ~13 min     ~5 min
```

## 57.2 Coverage Checklist

For every system you design, learn to go through the following. In an interview this is a menu to pick deep dives from, not a fixed order.

- [ ] Requirements
  - [ ] Functional requirements
  - [ ] Non-functional requirements
- [ ] Scale estimation
- [ ] API design
- [ ] Data model
- [ ] High-level architecture
- [ ] Component selection
- [ ] Database choice
- [ ] Caching
- [ ] Load balancing
- [ ] Async processing
- [ ] Partitioning
- [ ] Replication
- [ ] Failure handling
- [ ] Security
- [ ] Observability
- [ ] Bottlenecks
- [ ] Trade-offs
- [ ] Cost considerations

---

# 58. System Design Case Studies

## 58.1 Beginner

- [ ] URL Shortener
- [ ] Pastebin
- [ ] Unique ID Generator
- [ ] Rate Limiter (single node → distributed)
- [ ] Leaderboard
- [ ] Search Autocomplete (Typeahead)
- [ ] Notification Service (single region → global)
- [ ] File Upload Service / Image Storage
- [ ] Scale a web app from one server to millions of users (warm-up walkthrough)
- [ ] Likes / View Counter

## 58.2 Intermediate

- [ ] News Feed (Twitter/X, Instagram)
- [ ] Chat (WhatsApp)
- [ ] Video Streaming (YouTube, Netflix)
- [ ] File Sync (Dropbox, Google Drive)
- [ ] Ride-sharing System (Uber)
- [ ] Proximity Search (Yelp)
- [ ] Food Delivery System
- [ ] Ticket Booking System (BookMyShow / Ticketmaster)
- [ ] E-commerce Checkout + Flash Sale
- [ ] Payment System / Wallet
- [ ] Web Crawler
- [ ] Job Scheduler
- [ ] Online Judge / Code Execution (LeetCode)
- [ ] Hotel / Airbnb Reservation (date-range inventory)
- [ ] Dating App (Tinder: swipes, nearby profiles) *(optional)*
- [ ] Reddit / Quora (comment trees, voting, ranking) *(optional)*
- [ ] Nearby Friends (moving users) *(optional)*
- [ ] Live Comments on a broadcast *(optional)*

## 58.3 Advanced

> Some of these need items marked optional elsewhere: Distributed Key-Value Store (27: quorum, read repair, hinted handoff, Merkle trees; 35: gossip, vector clocks), Real-time Collaboration (50: OT vs CRDT), Metrics Platform (41 and 55: time-series), Ad Click Aggregator (46: Count-Min Sketch, HyperLogLog), Object Storage (43: erasure coding).

- [ ] Distributed Key-Value Store
- [ ] Distributed Cache
- [ ] Distributed Message Queue
- [ ] Search Engine / Large-scale Search & Indexing System
- [ ] Real-time Collaboration System (Google Docs)
- [ ] Metrics / Monitoring Platform + Logging System
- [ ] Ad Click Aggregator / Top-K
- [ ] Object Storage (S3-style) / Distributed File System
- [ ] Large-scale Recommendation System *(optional)*
- [ ] LLM Chat Service, ChatGPT-style *(optional)*
- [ ] Stock Exchange / Trading Platform *(optional)*
- [ ] Google Maps (tiles, routing, ETA) *(optional)*

---

# 59. The "Why" Checklist

For **EVERY concept, technology, data structure, algorithm, or architecture component**, answer:

- [ ] What problem does it solve?
- [ ] Why does this problem exist?
- [ ] How does it solve the problem?
- [ ] How does it work internally?
- [ ] What are the alternatives?
- [ ] Why would I choose this over the alternatives?
- [ ] What are the disadvantages?
- [ ] What happens when it fails?
- [ ] How does it scale?
- [ ] What bottleneck does it introduce?
- [ ] What consistency/reliability guarantees does it provide?
- [ ] What does it cost?
- [ ] When should I NOT use it?
- [ ] How would I implement a basic version myself?
- [ ] Where is it used in real systems?

---

# 60. Overall Learning Structure

```text
                    COMPUTER SCIENCE
                          │
          ┌───────────────┴───────────────┐
          │                               │
         DSA                         SYSTEM DESIGN
          │                               │
    ┌─────┴─────┐                   ┌─────┴─────┐
    │           │                   │           │
Data Structures Algorithms         LLD         HLD
    │           │                   │           │
    │           │                OOP/SOLID      │
    │           │                Patterns       │
    │           │                   │           │
    └─────┬─────┘                   └─────┬─────┘
          │                               │
          └───────────────┬───────────────┘
                          │
                  SYSTEM FUNDAMENTALS
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
     Networks          Databases        Operating
                                          Systems
        │                 │                 │
        └─────────────────┼─────────────────┘
                          │
                          ▼
                 DISTRIBUTED SYSTEMS
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
      Cache            Queue            Kafka
        │                 │                 │
       CDN             Redis          Replication
        │                 │                 │
        └─────────────────┼─────────────────┘
                          │
                          ▼
                  LARGE-SCALE SYSTEMS
                          │
                          ▼
                  REAL ARCHITECTURES
                          │
                          ▼
                  SYSTEM DESIGN
```

---

# 61. Final Master Checklist

## DSA

- [ ] Complexity Analysis
- [ ] Arrays
- [ ] Strings
- [ ] Linked Lists
- [ ] Stacks
- [ ] Queues
- [ ] Python for DSA
- [ ] Bit Manipulation
- [ ] Math Basics
- [ ] Hash Tables
- [ ] Recursion
- [ ] Backtracking
- [ ] Trees
- [ ] Binary Tree Techniques
- [ ] BST
- [ ] Balanced Trees
- [ ] Heaps
- [ ] Tries
- [ ] Graphs
- [ ] Graph Algorithms
- [ ] Minimum Spanning Trees
- [ ] Shortest Path
- [ ] Sorting
- [ ] Searching
- [ ] Problem-Solving Patterns
- [ ] Greedy Algorithms
- [ ] Dynamic Programming
- [ ] Divide & Conquer
- [ ] Advanced DSA *(optional)*

## OOP

- [ ] Classes & Objects
- [ ] Encapsulation
- [ ] Abstraction
- [ ] Inheritance
- [ ] Polymorphism
- [ ] Composition
- [ ] Aggregation & Association
- [ ] Interfaces
- [ ] Abstract Classes
- [ ] Coupling
- [ ] Cohesion
- [ ] Composition vs Inheritance
- [ ] Dependency Injection
- [ ] Immutability & Value Objects
- [ ] OOP in Python (dunder methods, ABC vs Protocol, dataclasses, enums, type hints)

## SOLID

- [ ] Single Responsibility Principle (SRP)
- [ ] Open/Closed Principle (OCP)
- [ ] Liskov Substitution Principle (LSP)
- [ ] Interface Segregation Principle (ISP)
- [ ] Dependency Inversion Principle (DIP)

## Design Principles

- [ ] DRY
- [ ] KISS
- [ ] YAGNI
- [ ] Separation of Concerns
- [ ] Law of Demeter
- [ ] Program to an Interface
- [ ] Dependency Inversion vs Dependency Injection vs IoC

## Design Patterns

### Creational

- [ ] Simple Factory
- [ ] Factory Method
- [ ] Abstract Factory
- [ ] Builder
- [ ] Singleton
- [ ] Prototype

### Structural

- [ ] Adapter
- [ ] Decorator
- [ ] Facade
- [ ] Proxy
- [ ] Composite
- [ ] Bridge
- [ ] Flyweight *(optional)*

### Behavioral

- [ ] Strategy
- [ ] Observer
- [ ] Command
- [ ] State
- [ ] Template Method
- [ ] Chain of Responsibility
- [ ] Iterator
- [ ] Mediator
- [ ] Memento *(optional)*
- [ ] Visitor *(optional)*
- [ ] Interpreter *(optional)*

### Comparisons & Non-GoF

- [ ] Repository
- [ ] Look-Alike Patterns Compared
- [ ] Layered Structure (controller / service / repository)
- [ ] Patterns in Python

## LLD

- [ ] Requirements
- [ ] Entities
- [ ] Responsibilities
- [ ] Relationships
- [ ] Public API First
- [ ] Class Diagrams
- [ ] Sequence & State Diagrams
- [ ] Interfaces
- [ ] Extensibility
- [ ] Maintainability
- [ ] Testability
- [ ] Error Handling
- [ ] Machine Coding Round
- [ ] Interview Formats (machine coding vs 45-minute OOD round)
- [ ] Unit Tests & Test Doubles
- [ ] Concurrency
- [ ] Thread Safety
- [ ] Resource Pooling

## LLD Practice

- [ ] Parking Lot
- [ ] Elevator
- [ ] Library Management
- [ ] ATM
- [ ] Vending Machine
- [ ] Chess
- [ ] Tic-Tac-Toe
- [ ] Snake and Ladder
- [ ] Ride-Sharing
- [ ] Notification System
- [ ] Logger
- [ ] Rate Limiter
- [ ] Splitwise
- [ ] LRU Cache
- [ ] In-Memory Key-Value Store
- [ ] Movie Ticket Booking
- [ ] Pub/Sub / In-Memory Message Queue
- [ ] Online Shopping
- [ ] Car Rental / Hotel Booking
- [ ] Bounded Blocking Queue *(optional)*
- [ ] Task / Job Scheduler *(optional)*
- [ ] Meeting-Room Scheduler *(optional)*
- [ ] In-Memory File System *(optional)*
- [ ] Text Editor with Undo/Redo *(optional)*
- [ ] Digital Wallet *(optional)*
- [ ] Stack Overflow *(optional)*
- [ ] Task Board (Trello / Jira) *(optional)*
- [ ] Stock Exchange / Order Book *(optional)*
- [ ] Locker System *(optional)*
- [ ] Thread Pool / Connection Pool *(optional)*

## Operating Systems

- [ ] Processes
- [ ] Process Creation & Signals
- [ ] Threads
- [ ] Context Switching
- [ ] CPU Scheduling
- [ ] Thread Pools
- [ ] IPC
- [ ] Concurrency
- [ ] Parallelism
- [ ] Mutex
- [ ] Semaphore
- [ ] Condition Variables
- [ ] Race Conditions
- [ ] Deadlocks
- [ ] Virtual Memory
- [ ] Paging
- [ ] Swapping & Thrashing
- [ ] Memory Allocation
- [ ] File Systems
- [ ] Sequential vs Random I/O
- [ ] File Descriptors
- [ ] User vs Kernel Space
- [ ] System Calls
- [ ] I/O Models & Event Loop
- [ ] Python Concurrency Model (GIL, threading / multiprocessing / asyncio)

## Networking & Web/APIs

- [ ] IP
- [ ] TCP
- [ ] UDP
- [ ] OSI
- [ ] TCP/IP Model
- [ ] Sockets
- [ ] DNS
- [ ] HTTP
- [ ] HTTP Redirects & Headers
- [ ] HTTP Caching
- [ ] Cookies & Sessions
- [ ] Cookie Attributes & Same-Origin Policy
- [ ] HTTPS
- [ ] TLS
- [ ] HTTP/1.1
- [ ] HTTP/2
- [ ] HTTP/3
- [ ] Connection Pooling
- [ ] WebSockets
- [ ] SSE
- [ ] Long Polling
- [ ] REST
- [ ] RPC
- [ ] gRPC
- [ ] API Versioning
- [ ] Pagination
- [ ] Idempotency Keys
- [ ] Webhooks
- [ ] CORS

## Databases

- [ ] SQL
- [ ] Relational Databases
- [ ] Data Modeling
- [ ] Normalization
- [ ] Denormalization
- [ ] Indexes
- [ ] B-Trees
- [ ] Index Usage Rules
- [ ] Transactions
- [ ] ACID
- [ ] Isolation Levels
- [ ] Locking & MVCC
- [ ] Storage Engines (WAL, B-tree vs LSM)
- [ ] Query Performance (EXPLAIN, N+1, connection pooling)
- [ ] Replication
- [ ] Read Replicas
- [ ] Replication-Lag Anomalies
- [ ] Replication Topologies
- [ ] Partitioning
- [ ] Sharding
- [ ] Consistent Hashing
- [ ] Secondary Indexes on Sharded Data
- [ ] Distributed Transactions (2PC)
- [ ] NoSQL
- [ ] SQL vs NoSQL
- [ ] Store Landscape (PostgreSQL, MySQL, DynamoDB, Cassandra, MongoDB)
- [ ] OLTP vs OLAP
- [ ] Specialized Stores (search, time-series, vector)

## System Design Building Blocks

- [ ] Client-Server
- [ ] Reverse Proxy
- [ ] Load Balancer (L4 vs L7, algorithms, high availability)
- [ ] API Gateway
- [ ] CDN
- [ ] Cache (strategies, eviction, invalidation, stampede / hot keys)
- [ ] Redis
- [ ] Message Queue (delivery guarantees, dead-letter queue)
- [ ] Kafka (partitions, offsets, consumer groups)
- [ ] Service Discovery
- [ ] Microservices
- [ ] Event-Driven Architecture
- [ ] Object Storage (presigned URLs, multipart upload)
- [ ] Rate Limiting
- [ ] Unique ID Generation
- [ ] Probabilistic Data Structures
- [ ] Search & Indexing
- [ ] Geospatial Indexing
- [ ] Batch & Stream Processing
- [ ] Real-Time Delivery & Fan-out
- [ ] Background Jobs & Workflows
- [ ] Media Processing & Streaming

## Distributed Systems

- [ ] Scalability
- [ ] Availability
- [ ] Reliability
- [ ] Fault Tolerance
- [ ] CAP Theorem
- [ ] PACELC
- [ ] Consistency Models
- [ ] Linearizability vs Serializability
- [ ] Replication
- [ ] Partitioning
- [ ] Quorum
- [ ] Leader Election
- [ ] Failure Detection & Split-Brain
- [ ] Consensus
- [ ] Raft (concept level)
- [ ] Coordination Services
- [ ] Distributed Locks
- [ ] Clocks & Time
- [ ] Partial Failures
- [ ] Network Failures

## Reliability

- [ ] Single Point of Failure
- [ ] Redundancy
- [ ] Failover
- [ ] Active-Passive vs Active-Active
- [ ] Timeouts
- [ ] Retries
- [ ] Exponential Backoff
- [ ] Jitter
- [ ] Circuit Breaker
- [ ] Bulkhead
- [ ] Backpressure
- [ ] Load Shedding
- [ ] Cascading Failures
- [ ] Graceful Degradation
- [ ] Idempotency
- [ ] Backup
- [ ] Disaster Recovery
- [ ] RTO
- [ ] RPO

## Scalability & Architecture

- [ ] Vertical vs Horizontal Scaling
- [ ] Autoscaling
- [ ] Stateless vs Stateful
- [ ] Read-Heavy vs Write-Heavy
- [ ] Bottleneck Identification
- [ ] Capacity Planning
- [ ] Saga
- [ ] Transactional Outbox & CDC
- [ ] Event Sourcing & CQRS
- [ ] Cross-Service Queries (API composition)
- [ ] Live Migration (strangler fig, dual-write → backfill → cutover)

## Observability

- [ ] Logging
- [ ] Metrics
- [ ] Tracing
- [ ] Structured Logging
- [ ] Correlation IDs
- [ ] Distributed Tracing
- [ ] Latency (percentiles)
- [ ] Throughput
- [ ] Error Rate
- [ ] Saturation
- [ ] Alerting
- [ ] SLI
- [ ] SLO
- [ ] SLA

## Deployment & Operations

- [ ] Containers & Kubernetes Basics
- [ ] CI/CD
- [ ] Deploy vs Release
- [ ] Rolling / Blue-Green / Canary Releases
- [ ] Recreate, Shadow & A/B Releases
- [ ] Feature Flags
- [ ] Rollback & Schema Migrations
- [ ] Semantic vs Calendar Versioning
- [ ] Version Ranges & Lock Files
- [ ] Git Tags vs Releases
- [ ] Release Stages, LTS & EOL
- [ ] Multi-AZ vs Multi-Region

## Security

- [ ] Authentication
- [ ] Authorization
- [ ] RBAC / ABAC
- [ ] Encryption (at rest, in transit)
- [ ] Hashing vs Encryption vs Encoding
- [ ] TLS
- [ ] Password Hashing
- [ ] Sessions
- [ ] JWT
- [ ] OAuth 2.0 & OpenID Connect
- [ ] Access Tokens
- [ ] Refresh Tokens
- [ ] API Keys
- [ ] Rate Limiting
- [ ] Secrets Management
- [ ] Least Privilege
- [ ] Common Web Vulnerabilities (OWASP)

## System Design Practice

- [ ] Interview Delivery (requirements → entities → API → high-level design → deep dives)
- [ ] Assessment Criteria & Level Expectations
- [ ] Back-of-Envelope Estimation
- [ ] Common System Design Patterns
- [ ] Requirements
- [ ] Scale Estimation
- [ ] API Design
- [ ] Data Modeling
- [ ] Architecture
- [ ] Component Selection
- [ ] Database Selection
- [ ] Caching
- [ ] Load Balancing
- [ ] Async Processing
- [ ] Partitioning
- [ ] Replication
- [ ] Failure Handling
- [ ] Security
- [ ] Observability
- [ ] Bottlenecks
- [ ] Trade-offs
- [ ] Cost

## AI-Era Systems *(optional)*

- [ ] LLM as a Dependency
- [ ] RAG & Vector Search
- [ ] Model Gateway & Caching
- [ ] Inference Serving
- [ ] Agents & Guardrails

## Case Studies

- [ ] URL Shortener
- [ ] Pastebin
- [ ] Unique ID Generator
- [ ] Rate Limiter
- [ ] Leaderboard
- [ ] Search Autocomplete
- [ ] Notification Service
- [ ] File Upload / Image Storage
- [ ] Scale from One Server to Millions of Users
- [ ] Likes / View Counter
- [ ] News Feed (Twitter/X, Instagram)
- [ ] Chat (WhatsApp)
- [ ] Video Streaming (YouTube, Netflix)
- [ ] File Sync (Dropbox, Google Drive)
- [ ] Ride-sharing (Uber)
- [ ] Proximity Search
- [ ] Food Delivery
- [ ] Ticket Booking
- [ ] E-commerce Checkout + Flash Sale
- [ ] Payment System
- [ ] Web Crawler
- [ ] Job Scheduler
- [ ] Online Judge (LeetCode)
- [ ] Hotel / Airbnb Reservation
- [ ] Dating App (Tinder) *(optional)*
- [ ] Reddit / Quora *(optional)*
- [ ] Nearby Friends *(optional)*
- [ ] Live Comments *(optional)*
- [ ] Distributed Key-Value Store
- [ ] Distributed Cache
- [ ] Distributed Message Queue
- [ ] Search Engine
- [ ] Real-time Collaboration
- [ ] Monitoring & Logging Platform
- [ ] Ad Click Aggregator / Top-K
- [ ] Object Storage
- [ ] Recommendation System *(optional)*
- [ ] LLM Chat Service *(optional)*
- [ ] Stock Exchange *(optional)*
- [ ] Google Maps *(optional)*

---

# 62. The Final Goal

By the end, you should be able to take **any unfamiliar technical problem** and reason about it like this:

```text
                    PROBLEM
                       │
                       ▼
              What problem exists?
                       │
                       ▼
                Requirements
                       │
                       ▼
              What data do I have?
                       │
                       ▼
              Which data structure?
                       │
                       ▼
              Which algorithm?
                       │
                       ▼
              What's the complexity?
                       │
                       ▼
              Is the solution scalable?
                       │
                       ▼
              Where is the bottleneck?
                       │
                       ▼
              Can I cache anything?
                       │
                       ▼
              Do I need a queue?
                       │
                       ▼
              Do I need replication?
                       │
                       ▼
              Do I need partitioning?
                       │
                       ▼
              What happens if it fails?
                       │
                       ▼
              What consistency do I need?
                       │
                       ▼
              What are the trade-offs?
                       │
                       ▼
              What does it cost?
                       │
                       ▼
                 FINAL DESIGN
```

---

# Appendix: Study Resources (checked December 2026)

All of these have written notes; the Python ones have real Python code. Prices and free tiers change, so re-check before paying for anything.

## DSA (Python)

- [NeetCode](https://neetcode.io) — roadmap, then NeetCode 150, then 250. Main path and practice list (free).
- [AlgoMaster DSA course](https://algomaster.io/learn/dsa) — written pattern notes with a Python tab (text version free as of December 2026).
- [hello-algo](https://github.com/krahets/hello-algo) — illustrated fundamentals book with Python code (free).
- [Tech Interview Handbook](https://www.techinterviewhandbook.org) — topic cheat sheets for revision (free; notes only).

## LLD (Python)

- [Hello Interview: LLD in a Hurry](https://www.hellointerview.com/learn/low-level-design/in-a-hurry/introduction) — delivery framework, principles and patterns with Python tabs (core free).
- [Refactoring.Guru: design patterns in Python](https://refactoring.guru/design-patterns/python) — pattern reference (free online).
- [awesome-low-level-design](https://github.com/ashishps1/awesome-low-level-design) — Python solutions to the standard problems (free). The code is Java-style; rewrite each one in idiomatic Python.
- [Codezym](https://codezym.com) and [workat.tech machine coding](https://workat.tech/machine-coding/practice) — timed practice; Codezym accepts Python.
- [Python free-threading guide](https://docs.python.org/3/howto/free-threading-python.html) — what changes for thread safety without the GIL.

## HLD

- [Hello Interview: System Design in a Hurry](https://www.hellointerview.com/learn/system-design) — delivery framework, core concepts and problem breakdowns (framework and most concepts free; about half the breakdowns are paid).
- *Designing Data-Intensive Applications*, 2nd edition (Kleppmann & Riccomini, 2026) — the theory book; read slowly across the year.
- [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) — free written notes; lightly maintained (one new chapter in 2026).
- [system-design-primer](https://github.com/donnemartin/system-design-primer) — use as a checklist only; it now gets little beyond link fixes.
- [Pramp (now Aced Practice)](https://www.pramp.com) — free peer mock interviews.

## Interview format note (2026)

- Meta's coding loop now includes an AI-assisted round, and Google is piloting one. Alongside classic DSA, practice reading, debugging and extending unfamiliar multi-file code with an AI assistant.
