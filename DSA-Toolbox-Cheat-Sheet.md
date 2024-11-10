# 📋 DSA Toolbox Cheat Sheet 💻

## 🔍 Search Algorithms
1. **BinarySearch** 🔎:
   - How: Performs binary search on a sorted array.
   - Time Complexity: O(log n)
   - Space Complexity: O(1)
   - When to Use: For searching in sorted arrays. 📈

2. **ExponentialSearch** ⚡:
   - How: Searches for a value by first finding the range where the value exists and then performing binary search.
   - Time Complexity: O(log n)
   - Space Complexity: O(1)
   - When to Use: For large datasets where the search range is unknown. 🌍

3. **HybridSearch** 🔄:
   - How: Combines linear search for small datasets and binary search for large datasets.
   - Time Complexity: O(n) for small data, O(log n) for large data.
   - Space Complexity: O(1)
   - When to Use: When the dataset size varies and needs adaptive searching. ⚖️

4. **LinearSearch** 🏃‍♂️:
   - How: Searches each element in a list until the target is found.
   - Time Complexity: O(n)
   - Space Complexity: O(1)
   - When to Use: For small or unsorted datasets. 🔎

5. **TernarySearch** 🔢:
   - How: Similar to binary search but divides the range into three parts instead of two.
   - Time Complexity: O(log₃ n)
   - Space Complexity: O(1)
   - When to Use: For sorted arrays when binary search can be improved. ⚖️

---

## ⚙️ Sort Algorithms
1. **HeapSort** ⛓️:
   - How: Sorts an array using a heap data structure.
   - Time Complexity: O(n log n)
   - Space Complexity: O(1)
   - When to Use: When space is constrained, and stability isn't a requirement. 🧳

2. **MergeSort** 🔄:
   - How: Divides the array into two halves, recursively sorts them, and then merges the sorted halves.
   - Time Complexity: O(n log n)
   - Space Complexity: O(n)
   - When to Use: For large datasets or linked lists. 📊

3. **TimSort** ⏱️:
   - How: Hybrid sorting algorithm derived from merge sort and insertion sort.
   - Time Complexity: O(n log n) in average, O(n) in best case
   - Space Complexity: O(n)
   - When to Use: Built-in JavaScript sorting for practical real-world use. 🏙️

---

## 🧠 Cache Algorithms
1. **LFU (Least Frequently Used)** 🚶‍♂️:
   - How: Evicts the least frequently accessed items.
   - Time Complexity: O(1) for access and O(log n) for evicting.
   - Space Complexity: O(n)
   - When to Use: When you want to evict the least used items first. ❌

2. **LRU (Least Recently Used)** 🕰️:
   - How: Evicts the least recently used items.
   - Time Complexity: O(1) for access and eviction.
   - Space Complexity: O(n)
   - When to Use: When you want to evict the least recently used items. 🔄

---

## 🏗️ Heaps
1. **MaxHeap** 🔝:
   - How: A binary tree where each parent node is greater than its children.
   - Time Complexity: O(log n) for insertion, O(1) for extracting the max.
   - Space Complexity: O(n)
   - When to Use: When you need priority queues. ⏫

2. **MinHeap** 🔽:
   - How: A binary tree where each parent node is smaller than its children.
   - Time Complexity: O(log n) for insertion, O(1) for extracting the min.
   - Space Complexity: O(n)
   - When to Use: When you need a structure where the smallest element is accessed first. 🌱

---

## 🔗 Linked List
1. **LinkedList** 🔗:
   - How: A collection of nodes where each node contains data and a reference to the next node.
   - Time Complexity: O(n) for search and insert.
   - Space Complexity: O(n)
   - When to Use: When you need dynamic insertion and deletion. ➕

2. **DoublyLinkedList** 🔄:
   - How: A linked list where each node has references to both its next and previous nodes.
   - Time Complexity: O(n) for search and insert.
   - Space Complexity: O(n)
   - When to Use: When you need bidirectional traversal. ↔️

---

## 🚪 Queue
1. **Queue** 🏃‍♀️:
   - How: A collection that follows FIFO (First-In, First-Out) order.
   - Time Complexity: O(1) for enqueue and dequeue.
   - Space Complexity: O(n)
   - When to Use: When you need FIFO behavior, such as task scheduling. ⏱️

---

## 🏗️ Stack
1. **Stack** 🧳:
   - How: A collection that follows LIFO (Last-In, First-Out) order.
   - Time Complexity: O(1) for push and pop.
   - Space Complexity: O(n)
   - When to Use: For reversing operations, backtracking, etc. 🔄

---

## 🌲 Treaps
1. **Treap** 🎲:
   - How: A binary search tree with heap properties to maintain balance.
   - Time Complexity: O(log n)
   - Space Complexity: O(n)
   - When to Use: When you need efficient search and balanced tree operations. ⚖️

---

## 🌳 Trees
1. **AVLTree** (Self-Balanced BST) 🏋️‍♂️:
   - How: A binary search tree with automatic rebalancing.
   - Time Complexity: O(log n) for insert, delete, and search.
   - Space Complexity: O(n)
   - When to Use: For maintaining balance during frequent insertions and deletions. ⚖️

2. **BTree** 📚:
   - How: A self-balancing tree data structure commonly used for storing data in databases.
   - Time Complexity: O(log n) for insert, delete, and search.
   - Space Complexity: O(n)
   - When to Use: For efficiently handling large datasets in databases. 🏢

3. **BinarySearchTree** 🌲:
   - How: A binary tree where each node has at most two children and maintains sorted order.
   - Time Complexity: O(log n) for insert, delete, and search (average case).
   - Space Complexity: O(n)
   - When to Use: For search operations in ordered datasets. 🔍

4. **RedBlackTree** 🔴⚫:
   - How: A self-balancing binary search tree with additional properties to ensure balanced height.
   - Time Complexity: O(log n) for insert, delete, and search.
   - Space Complexity: O(n)
   - When to Use: When balanced tree properties are needed for dynamic datasets. 🔄

5. **Trie** 🔡:
   - How: A tree-like data structure used to store associative arrays.
   - Time Complexity: O(m) where m is the length of the word being searched or inserted.
   - Space Complexity: O(n)
   - When to Use: For prefix-based search operations, such as autocomplete. 🔍

---

## 🔢 Probabilistic Data Structures
1. **HyperLogLog** (Cardinality) 🧮:
   - How: A probabilistic algorithm for estimating the cardinality of a dataset.
   - Time Complexity: O(1)
   - Space Complexity: O(1)
   - When to Use: For counting unique elements in large data sets. 🔢

2. **CountMinSketch** (Frequency) 📊:
   - How: A probabilistic data structure for approximating the frequency of elements.
   - Time Complexity: O(1)
   - Space Complexity: O(w * d)
   - When to Use: When exact counts are not required, and space efficiency is critical. 📉

3. **BloomFilter** (Membership) 🌸:
   - How: A probabilistic data structure for checking whether an element is a member of a set.
   - Time Complexity: O(k) where k is the number of hash functions.
   - Space Complexity: O(m)
   - When to Use: For set membership checks with some false positives. 🚫

4. **SkipList** (Ordered) ⬆️:
   - How: A probabilistic alternative to balanced trees, allowing fast search, insertion, and deletion.
   - Time Complexity: O(log n)
   - Space Complexity: O(n)
   - When to Use: For ordered set implementations with efficient search operations. 🔍

5. **TDigest** (Quantile) 🔢:
   - How: A data structure for accurate approximate quantile calculations.
   - Time Complexity: O(log k)
   - Space Complexity: O(n)
   - When to Use: When you need efficient quantile approximations in large datasets. 🎯

6. **MinHash & SimHash** (Similarity) 🔎:
   - How: Probabilistic algorithms for estimating the similarity between sets.
   - Time Complexity: O(n)
