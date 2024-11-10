# DSA Toolbox

## 🔍 Search Algorithms

1. **BinarySearch** 🔎:
   - How: Performs binary search on a **sorted array** by dividing the search interval in half with each step.
   - Requires: **Sorted data**
   - Time Complexity: O(log n)
   - Space Complexity: O(1)
   - When to Use: For searching in sorted arrays where fast lookup is needed.

2. **ExponentialSearch** ⚡:
   - How: Starts by finding a range within the **sorted dataset** where the target could reside by exponentially expanding the search range, then applies binary search within that range.
   - Requires: **Sorted data**
   - Time Complexity: O(log n)
   - Space Complexity: O(1)
   - When to Use: For large sorted datasets where the location of the search value is unknown.

3. **HybridSearch** 🔄:
   - How: Uses linear search for small datasets and binary search for larger, sorted datasets, adapting based on dataset size.
   - Requires: Unsorted for linear, **Sorted for binary**
   - Time Complexity: O(n) for small data, O(log n) for large data
   - Space Complexity: O(1)
   - When to Use: Adaptive search for varying dataset sizes, improving efficiency when sorting is inconsistent.

4. **LinearSearch** 🏃‍♂️:
   - How: Sequentially checks each element until the target is found, requiring no sorting.
   - Requires: Unsorted or sorted data
   - Time Complexity: O(n)
   - Space Complexity: O(1)
   - When to Use: For small or unsorted datasets where simplicity is prioritized.

5. **TernarySearch** 🔢:
   - How: Divides the search range into three parts rather than two, refining the interval in **sorted data**.
   - Requires: **Sorted data**
   - Time Complexity: O(log₃ n)
   - Space Complexity: O(1)
   - When to Use: For sorted arrays, potentially improving upon binary search in some cases.

---

## ⚙️ Sort Algorithms

1. **HeapSort** ⛓️:
   - How: Constructs a max-heap to repeatedly extract the maximum element for ordering the array.
   - Requires: Unsorted data
   - Time Complexity: O(n log n)
   - Space Complexity: O(1)
   - When to Use: When stability is not required, and space is limited.

2. **MergeSort** 🔄:
   - How: Recursively divides the array and merges sorted halves.
   - Requires: Unsorted data
   - Time Complexity: O(n log n)
   - Space Complexity: O(n)
   - When to Use: When working with linked lists or large datasets.

3. **TimSort** ⏱️:
   - How: Hybrid sorting algorithm using merge and insertion sorts, leveraging already sorted parts.
   - Requires: Unsorted data (but adapts well to partially sorted)
   - Time Complexity: O(n log n) on average, O(n) in best cases
   - Space Complexity: O(n)
   - When to Use: Built-in JavaScript sort for efficient, real-world usage.

---

## 🧠 Cache Algorithms

1. **LFU (Least Frequently Used)** 🚶‍♂️:
   - How: Evicts the least frequently accessed items.
   - Time Complexity: O(1) for access, O(log n) for eviction
   - Space Complexity: O(n)
   - When to Use: For evicting the least-used items first.

2. **LRU (Least Recently Used)** 🕰️:
   - How: Evicts the least recently used items.
   - Time Complexity: O(1) for access and eviction
   - Space Complexity: O(n)
   - When to Use: When prioritizing recently accessed items.

---

## 🏗️ Heaps

1. **MaxHeap** 🔝:
   - How: Binary tree where each parent node is greater than its children.
   - Requires: Unsorted data (internally ordered)
   - Time Complexity: O(log n) for insertion
   - Space Complexity: O(n)
   - When to Use: When a max-priority queue is needed.

2. **MinHeap** 🔽:
   - How: A binary tree where each parent node is smaller than its children.
   - Requires: Unsorted data (internally ordered)
   - Time Complexity: O(log n) for insertion, O(1) for extracting the min
   - Space Complexity: O(n)
   - When to Use: For priority queues where the smallest element needs quick access.

---

## 🔗 Linked List

1. **LinkedList** 🔗:
   - How: Collection of nodes, each with a reference to the next node.
   - Requires: Unsorted or sorted data
   - Time Complexity: O(n) for search
   - Space Complexity: O(n)
   - When to Use: For dynamic insertion/deletion.

2. **DoublyLinkedList** 🔄:
   - How: A linked list where each node has references to both its next and previous nodes.
   - Requires: Unsorted or sorted data
   - Time Complexity: O(n) for search and insert
   - Space Complexity: O(n)
   - When to Use: For data structures that require bidirectional traversal.

---

## 🚪 Queue and Stack

### Queue

1. **Queue** 🏃‍♀️:
   - How: FIFO structure; elements are added at the rear and removed from the front.
   - Time Complexity: O(1) for enqueue/dequeue
   - Space Complexity: O(n)
   - When to Use: For task scheduling.

### Stack

1. **Stack** 🧳:
   - How: LIFO structure; elements are added and removed from the top.
   - Time Complexity: O(1) for push/pop
   - Space Complexity: O(n)
   - When to Use: For backtracking, undo operations.

---

## 🌳 Trees

1. **AVLTree** 🏋️‍♂️:
   - How: BST with self-balancing.
   - Requires: Sorted data for insertions.
   - Time Complexity: O(log n)
   - Space Complexity: O(n)
   - When to Use: When balancing is needed for frequent inserts/deletes.

2. **BinarySearchTree** 🌲:
   - How: BST that maintains sorted order.
   - Requires: Sorted or unsorted data for initial insertion.
   - Time Complexity: O(log n) average
   - Space Complexity: O(n)
   - When to Use: For ordered dataset searches.

3. **RedBlackTree** 🔴⚫:
   - How: A self-balancing binary search tree with properties ensuring balanced height after insertions and deletions.
   - Requires: Sorted or unsorted data (maintains balance automatically)
   - Time Complexity: O(log n) for insert, delete, and search
   - Space Complexity: O(n)
   - When to Use: For datasets with frequent inserts/deletes needing balanced structure.

4. **Trie** 🔡:
   - How: A tree-like structure used for storing associative arrays, typically strings, based on their prefix.
   - Requires: Unsorted data (organizes by prefixes)
   - Time Complexity: O(m) where m is the length of the word
   - Space Complexity: O(n)
   - When to Use: For prefix-based searches, such as autocomplete.

---

## 🔢 Probabilistic Data Structures

1. **HyperLogLog** 🧮:
   - How: Estimates the cardinality (number of unique elements) within a large dataset.
   - Requires: Unordered data
   - Time Complexity: O(1)
   - Space Complexity: O(1)
   - When to Use: For large datasets needing unique element count approximations.

2. **CountMinSketch** 📊:
   - How: Approximate structure for tracking frequency of items.
   - Requires: Unordered data
   - Time Complexity: O(1)
   - Space Complexity: O(w * d)
   - When to Use: For frequency counting when memory is constrained.

3. **BloomFilter** 🌸:
   - How: Probabilistic structure for set membership tests with some false positives.
   - Requires: Unordered data
   - Time Complexity: O(k) where k = hash functions used
   - Space Complexity: O(m)
   - When to Use: For fast membership checks with minimal memory.

4. **SkipList** ⬆️:
   - How: Data structure allowing fast search, insertion, and deletion by skipping over sections.
   - Requires: Unordered data (ordered internally by layers)
   - Time Complexity: O(log n)
   - Space Complexity: O(n)
   - When to Use: For ordered sets where balanced search is needed.

5. **TDigest** 🔢:
   - How: For accurate quantile calculations, approximating distributions.
   - Requires: Unordered data
   - Time Complexity: O(log k)
   - Space Complexity: O(n)
   - When to Use: For efficient quantile approximations in large datasets.

6. **MinHash & SimHash** 🔎:
   - How: Probabilistic algorithms for estimating the similarity between sets.
   - Time Complexity: O(n)
   - When to Use: For fast similarity checks in recommendation systems and document comparisons.
