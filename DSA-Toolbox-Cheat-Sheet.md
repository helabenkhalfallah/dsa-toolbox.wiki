## 🔍 Search Algorithms

1. **BinarySearch** 🔎:
   - **How**: A highly efficient search method that operates on a **sorted array** by repeatedly dividing the search interval in half. It begins by comparing the middle element of the array with the target value:
      1. If the middle element matches the target, the search is complete.
      2. If the middle element is greater than the target, Binary Search restricts the search to the left half of the array.
      3. If the middle element is less than the target, it restricts the search to the right half.
      This process repeats until the target is found or the interval is empty.
   - **Requires**: **Sorted data**; Binary Search only works on data that is in ascending or descending order.
   - **Time Complexity**: O(log n), as the array is halved with each step, leading to a logarithmic number of comparisons.
   - **Space Complexity**: O(1), requiring no additional storage aside from a few variables for indexing.
   - **When to Use**: Best suited for large, sorted datasets where the primary goal is fast lookup. Commonly used in applications like database indexing, dictionary search, and any scenario where data is pre-sorted for efficient retrieval.

2. **ExponentialSearch** ⚡:
   - **How**: Exponential Search is a two-phase search technique designed for large, sorted datasets. It begins by **finding an interval where the target might be located** using exponential growth, then performs a binary search within this narrowed range:
      1. **Exponential Range Expansion**: Starting from the first element, it checks elements at progressively larger intervals (1, 2, 4, 8, 16, etc.) until it finds an element greater than or equal to the target. This approach quickly locates a possible range containing the target.
      2. **Binary Search Within the Range**: Once an interval [low, high] is identified (where `target` is likely to be between these indices), Exponential Search performs a binary search within this range, leveraging the efficiency of binary search to find the exact position of the target.
   - **Requires**: **Sorted data**, as both exponential expansion and binary search rely on order to narrow down the search efficiently.
   - **Time Complexity**: O(log n), with the exponential range expansion taking O(log n) and the binary search within the narrowed range taking an additional O(log n) in the worst case.
   - **Space Complexity**: O(1), as it operates in place without requiring additional data structures.
   - **When to Use**: Exponential Search is particularly useful for very large, sorted datasets where the approximate position of the target is unknown, such as in **unbounded or infinite-length arrays** (e.g., data streams) or when accessing elements in a remote database or file where direct access is costly.

3. **HybridSearch** 🔄:
   - **How**: Combines **linear search for small datasets and binary search for larger ones**. The search type adapts based on dataset size.
   - **Requires**: Unsorted data for linear search, **Sorted data** for binary search
   - **Time Complexity**: O(n) for small data, O(log n) for large data
   - **Space Complexity**: O(1)
   - **When to Use**: Useful when the dataset size varies, optimizing efficiency without prior sorting.

4. **LinearSearch** 🏃‍♂️:
   - **How**: Sequentially checks each element until the target is found, making it suitable for unsorted data.
   - **Requires**: Unsorted or sorted data
   - **Time Complexity**: O(n)
   - **Space Complexity**: O(1)
   - **When to Use**: Best for small or unsorted datasets due to simplicity.

5. **TernarySearch** 🔢:
   - **How**: **Divides the search range into three parts instead of two**, refining the search in **sorted data** by comparing the target with two middle elements.
   - **Requires**: **Sorted data**
   - **Time Complexity**: O(log₃ n)
   - **Space Complexity**: O(1)
   - **When to Use**: For sorted arrays, potentially improving efficiency in some cases over binary search.

---

## ⚙️ Sort Algorithms

1. **HeapSort** ⛓️:
   - **How**: HeapSort first transforms the array into a **max-heap**, a binary tree where each parent node is greater than or equal to its children. It then repeatedly extracts the maximum element (the root of the heap) and places it at the end of the array, reducing the heap size and re-heapifying the remaining elements. This process results in a sorted array.
   - **Requires**: Unsorted data
   - **Time Complexity**: O(n log n), with O(log n) time for re-heapifying after each extraction and n extractions in total.
   - **Space Complexity**: O(1) for in-place sorting (assuming the heap is built in the input array).
   - **When to Use**: Ideal when memory is a constraint, as it sorts in place without additional memory. However, it does not maintain the relative order of equal elements (not stable), making it less suitable when sorting stability is required.

2. **MergeSort** 🔄:
   - **How**: MergeSort is a **divide-and-conquer** algorithm that recursively splits the array into halves, sorts each half, and then merges them back together in sorted order. The merging process ensures that each element is placed in the correct position, resulting in a fully sorted array.
   - **Requires**: Unsorted data
   - **Time Complexity**: O(n log n), as each level of recursion takes O(n) for merging, and there are O(log n) levels.
   - **Space Complexity**: O(n), as it requires additional storage for merging the sorted halves.
   - **When to Use**: MergeSort is stable and ideal for large datasets where sorting stability is important. It’s also well-suited for linked lists, as it doesn’t require random access to elements and can merge linked lists efficiently without additional space overhead.

3. **TimSort** ⏱️:
   - **How**: TimSort is a hybrid sorting algorithm based on MergeSort and Insertion Sort. It starts by breaking the array into small **runs** (sections of partially sorted elements), which it sorts individually using Insertion Sort. It then merges these sorted runs using a process similar to MergeSort. TimSort is particularly optimized for **real-world datasets**, where data often contains sorted or partially sorted sequences.
   - **Requires**: Unsorted data (but takes advantage of partially sorted sequences for efficiency)
   - **Time Complexity**: O(n log n) on average, O(n) in best cases when the data is already mostly sorted.
   - **Space Complexity**: O(n), as it requires additional memory to handle merging.
   - **When to Use**: TimSort is the default sort in JavaScript, Python, and Java because of its efficiency with real-world data. It’s particularly useful when handling datasets with pre-existing order, as it can exploit partially sorted runs to improve performance.

---

## 🧠 Cache Algorithms

1. **LFU (Least Frequently Used)** 🚶‍♂️:
   - **How**: LFU cache removes the items that have been accessed the fewest times when the cache reaches its capacity. Each item in the cache has an associated frequency count, which increments each time the item is accessed. When the cache is full and a new item needs to be added, the item with the lowest frequency count is evicted. If multiple items have the same frequency, the one that has been in the cache the longest is usually removed (to ensure predictable behavior).
   - **Time Complexity**: O(1) for access (using hash tables) and O(log n) for eviction (using priority queues or frequency lists).
   - **Space Complexity**: O(n), where n is the number of items in the cache.
   - **When to Use**: LFU is ideal for scenarios where items that are accessed most frequently are likely to be accessed again, such as in databases, content delivery networks, and recommendation systems where popular items need to stay in memory longer.

2. **LRU (Least Recently Used)** 🕰️:
   - **How**: LRU cache removes the least recently accessed items to make room for new entries. Each time an item is accessed, it is moved to the most recent position in the cache (typically represented by a linked list or doubly linked list). When the cache reaches its capacity, the item that hasn’t been accessed the longest is evicted. LRU maintains ordering based on recency of access, ensuring that recently accessed items stay in the cache.
   - **Time Complexity**: O(1) for access and eviction, as both can be efficiently managed with a hash table and doubly linked list.
   - **Space Complexity**: O(n), where n is the number of items in the cache.
   - **When to Use**: LRU is optimal when there is a high likelihood that recently accessed items will be accessed again soon. It’s commonly used in operating systems, database caches, and web browsers where user access patterns follow temporal locality (i.e., recently used items are likely to be reused in the near future).

---

## 🏗️ Heaps

1. **MaxHeap** 🔝:
   - **How**: A MaxHeap is a **binary tree** where each parent node has a value greater than or equal to its children. The largest element is always at the root. When elements are added, they “bubble up” if they are greater than their parent, ensuring the maximum element remains at the top. When the root (largest element) is removed, the last element in the heap takes its place, and it “bubbles down” to maintain the heap property.
   - **Requires**: Unsorted data; the heap organizes data internally.
   - **Time Complexity**: O(log n) for insertion and deletion, as elements may need to bubble up or down the tree.
   - **Space Complexity**: O(n) for storing all elements.
   - **When to Use**: MaxHeap is ideal for **priority queues** where quick access to the largest element is required. Common applications include scheduling algorithms, simulations, and implementing the HeapSort algorithm.

2. **MinHeap** 🔽:
   - **How**: A MinHeap is a **binary tree** where each parent node has a value less than or equal to its children, with the smallest element at the root. Similar to MaxHeap, insertion involves “bubbling up” smaller elements to maintain the order, and removing the root (smallest element) involves “bubbling down” the new root.
   - **Requires**: Unsorted data; the heap organizes data internally.
   - **Time Complexity**: O(log n) for insertion and deletion, as elements may need to adjust their position within the tree.
   - **Space Complexity**: O(n) for storing all elements.
   - **When to Use**: MinHeap is perfect for **priority queues** where quick access to the smallest element is important. It’s often used in algorithms like Dijkstra’s shortest path, Prim’s minimum spanning tree, and other scenarios where the smallest element must be processed first.

---

## 🔗 Linked List

1. **LinkedList** 🔗:
   - **How**: A **sequential collection of nodes** where each node contains data and a reference (or pointer) to the next node in the sequence. Unlike arrays, LinkedLists do not require contiguous memory, allowing nodes to be scattered in memory. New nodes can be added at the head, tail, or any position without shifting elements.
   - **Requires**: Unsorted or sorted data, depending on the application.
   - **Time Complexity**: 
      - O(n) for search, as it must traverse nodes sequentially.
      - O(1) for insertion or deletion at the head.
   - **Space Complexity**: O(n), where n is the number of nodes.
   - **When to Use**: Ideal when frequent insertions and deletions are required without shifting elements, such as in dynamic data structures, stacks, and queues. It’s also useful when memory reallocation is undesirable, as in implementing real-time applications or dynamic memory systems.

2. **DoublyLinkedList** 🔄:
   - **How**: Similar to a LinkedList, but with each node containing pointers to both the previous and next nodes. This bidirectional linking allows traversal in both forward and backward directions, improving flexibility. DoublyLinkedLists allow for efficient deletion and insertion at both ends, as well as the ability to delete nodes from the middle without needing access to the head.
   - **Requires**: Unsorted or sorted data, depending on the application.
   - **Time Complexity**: 
      - O(n) for search.
      - O(1) for insertion or deletion at both the head and tail.
   - **Space Complexity**: O(n), as each node requires additional memory to store a pointer to the previous node.
   - **When to Use**: Best when bidirectional traversal is needed, such as in browser history (moving back and forth between pages), undo/redo functionality in text editors, and implementing complex data structures like LRU caches. It’s also beneficial when frequent insertions and deletions are required at both ends.

---

## 🚪 Queue and Stack

### Queue

**Queue** 🏃‍♀️:
   - **How**: A **First-In-First-Out (FIFO)** data structure where elements are added to the rear (enqueue) and removed from the front (dequeue). This sequential order of operations ensures that the first element added is also the first to be removed. Queues can be implemented using arrays or linked lists, and are often circular to maximize space efficiency in fixed-size implementations.
   - **Time Complexity**: O(1) for both enqueue (adding an element to the rear) and dequeue (removing an element from the front), as these operations affect only the ends of the queue.
   - **Space Complexity**: O(n), where n is the number of elements in the queue.
   - **When to Use**: Ideal for processes that follow a **first-in, first-out order**, such as task scheduling, buffering data streams, handling requests in network traffic, and breadth-first search in graphs.

### Stack

**Stack** 🧳:
   - **How**: A **Last-In-First-Out (LIFO)** data structure where elements are added (pushed) and removed (popped) only from the top. This makes the most recently added element the first to be removed. Stacks can be implemented using arrays or linked lists, depending on whether a fixed or dynamic size is required.
   - **Time Complexity**: O(1) for push (adding an element to the top) and pop (removing an element from the top), as these operations only modify the top element.
   - **Space Complexity**: O(n), where n is the number of elements in the stack.
   - **When to Use**: Stacks are useful for **reversing elements**, handling **backtracking** tasks (like navigating back in browser history), and **managing function calls** in programming languages, as each function call is pushed onto the stack and removed upon completion. Stacks are also essential in algorithms for evaluating expressions and parsing.

---

## 🌳 Trees

1. **BinarySearchTree** 🌲:
   - **How**: A hierarchical structure where each node has up to two children. Nodes are arranged such that all values in the left subtree are less than the root, and all values in the right subtree are greater than the root. This organization maintains a **sorted order** for easy access.
   - **Requires**: Initially unsorted data for insertion; maintains ordered structure automatically after insertion.
   - **Time Complexity**: O(log n) on average for insert, search, and delete, but can degrade to O(n) if the tree becomes unbalanced.
   - **Space Complexity**: O(n)
   - **When to Use**: For applications needing efficient, dynamic insertion and deletion in a sorted structure, such as database indexing.

2. **AVLTree** 🏋️‍♂️:
   - **How**: A **self-balancing binary search tree** that ensures the height difference (balance factor) between the left and right subtrees of any node is at most 1, -1, or 0. When this balance factor exceeds these values due to an insertion or deletion, the AVL tree performs **rotations (single or double)** to restore balance. This self-balancing prevents the tree from becoming skewed, maintaining efficient search times.
   - **Requires**: Unsorted data; automatically orders and balances itself.
   - **Time Complexity**: O(log n) for insert, delete, and search
   - **Space Complexity**: O(n)
   - **When to Use**: Ideal for applications with frequent inserts and deletes, where balanced height is crucial for consistent performance, like in-memory databases and priority queues.

3. **RedBlackTree** 🔴⚫:
   - **How**: A **self-balancing binary search tree** that uses color properties and rotations to maintain balance. Each node is colored red or black, and these colors ensure that the longest path from the root to a leaf is no more than twice the length of the shortest path, keeping the tree height logarithmic. This color-coding allows it to balance itself after insertions or deletions without needing to be perfectly balanced.
   - **Requires**: Unsorted data; automatically balances and orders itself.
   - **Time Complexity**: O(log n) for insert, delete, and search
   - **Space Complexity**: O(n)
   - **When to Use**: Suitable for applications requiring frequent updates with guaranteed balance, such as associative containers (e.g., maps, sets) and memory management subsystems.

4. **Trie** 🔡:
   - **How**: A **prefix tree** where each node represents a character in a string, organizing words by common prefixes. Each path from the root to a leaf node spells out a word, enabling efficient storage and retrieval of words with shared prefixes stored only once. This makes Tries particularly effective for word-based operations.
   - **Requires**: Unsorted data; organizes words or sequences by shared prefixes.
   - **Time Complexity**: O(m) for insert, search, and delete, where m is the length of the word
   - **Space Complexity**: O(n * m), where n is the number of words and m is their average length
   - **When to Use**: For applications like autocomplete, dictionary implementations, spell-checking, and IP routing, where prefix-based searches are common and need to be efficient.

---

## 🔢 Probabilistic Data Structures

1. **HyperLogLog** 🧮:
   - **How**: A probabilistic algorithm for estimating the **count of unique elements** (cardinality) in a large dataset with minimal memory. HyperLogLog uses hash functions to map items into "buckets" and tracks the maximum number of leading zeroes in these hash values, which correlates with the cardinality of the dataset. This enables HyperLogLog to provide approximate counts using significantly less space than exact methods.
   - **Requires**: Unordered data
   - **Time Complexity**: O(1) for insertion and lookup
   - **Space Complexity**: O(1), requiring fixed memory that is independent of the dataset size
   - **When to Use**: Ideal for situations where approximate unique counts are sufficient, such as analytics, network monitoring, and large-scale logging systems where memory efficiency is critical.

2. **CountMinSketch** 📊:
   - **How**: A probabilistic structure that approximates the **frequency** of items in a data stream, using multiple hash functions to map items to a set of counters. Each counter approximates how many times an item has been observed, and the smallest counter for an item is taken as its frequency estimate. This approach provides a space-efficient way to approximate frequency at the cost of some accuracy (with no overestimation).
   - **Requires**: Unordered data
   - **Time Complexity**: O(1) for insertion and frequency estimation
   - **Space Complexity**: O(w * d), where `w` is the width (number of counters) and `d` is the depth (number of hash functions)
   - **When to Use**: Useful for tracking the frequency of items in data streams (like IP traffic, word counts) where memory is limited and exact counts are not required.

3. **BloomFilter** 🌸:
   - **How**: A probabilistic data structure for **membership testing** that can quickly check if an element is possibly in a set, with some false positives but no false negatives. Bloom filters use multiple hash functions to map elements to specific bits in a fixed-size bit array. If all bits for an element are set, the item may be in the set (with a chance of false positives); otherwise, it is definitely not in the set.
   - **Requires**: Unordered data
   - **Time Complexity**: O(k) for insertion and lookup, where `k` is the number of hash functions
   - **Space Complexity**: O(m), where `m` is the size of the bit array
   - **When to Use**: Ideal for fast membership checks in large datasets (e.g., spam filters, cache lookups) where occasional false positives are acceptable and memory needs to be conserved.

4. **SkipList** ⬆️:
   - **How**: A **layered list structure** that enables efficient search, insertion, and deletion operations by skipping over parts of the list, allowing it to behave like a balanced tree. Each element has links to nodes several steps ahead, making it possible to "skip" through the list in logarithmic time. SkipLists maintain elements in sorted order by creating multiple layers, which speeds up traversal.
   - **Requires**: Ordered data (ordering is achieved by layering)
   - **Time Complexity**: O(log n) for search, insertion, and deletion
   - **Space Complexity**: O(n) for storing the elements and their levels
   - **When to Use**: An alternative to balanced trees (like AVL or Red-Black Trees) for ordered data where search and update operations are needed, such as in database indexes and real-time data applications.

5. **TDigest** 🔢:
   - **How**: A data structure designed to **approximate quantiles** for large datasets, especially useful for computing high percentiles. TDigest clusters data points into centroids, which represent ranges of values, and uses these centroids to estimate quantiles with high accuracy. This structure is highly efficient for estimating percentiles over continuous data streams.
   - **Requires**: Unordered data
   - **Time Complexity**: O(log k) for insertion, where `k` is the number of centroids
   - **Space Complexity**: O(n) for storing centroids
   - **When to Use**: Best suited for applications requiring fast, approximate quantile estimates, such as latency measurement, real-time monitoring, and summarizing large datasets.

6. **MinHash & SimHash** 🔎:
   - **How**: Both MinHash and SimHash are **similarity estimation algorithms** that efficiently determine how similar two datasets are by representing each dataset as a compact "signature." MinHash is used for set similarity, while SimHash is more commonly used for vector or text similarity. Both generate compact representations that allow for quick comparison between datasets without full traversal.
   - **Time Complexity**: O(n) for creating a signature, where `n` is the number of elements or features in the dataset
   - **When to Use**: Ideal for applications needing **approximate similarity checks**, such as recommendation engines, document deduplication, and near-duplicate detection in large datasets.
