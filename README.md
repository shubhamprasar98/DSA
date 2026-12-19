# DSA Problems in Java

My solutions to 56 data structures and algorithms problems, written in Java and grouped by topic.
Each file has the problem statement, the approach, time and space complexity, and the code.

## Topics

- [BackTracking](#backtracking) (13)
- [Greedy](#greedy) (5)
- [Heap](#heap) (7)
- [LinkedList](#linkedlist) (8)
- [Stack](#stack) (7)
- [Tree](#tree) (16)

## BackTracking

| # | Problem | Time | Space |
|---|---|---|---|
| 1 | [Combination Sum (With Repetition)](BackTracking/Combination%20Sum%20%28With%20Repetition%29.md) | O(2^n) | O(T/N) -> Stack space(T = target, N = smallest element) |
| 2 | [Combination Sum (Without Repetition)](BackTracking/Combination%20Sum%20%28Without%20Repetition%29.md) | O(2^n) | O(n) |
| 3 | [Find All Unique Subsets](BackTracking/Find%20All%20Unique%20Subsets.md) | O(2^n) | O(2^n) |
| 4 | [Generate Valid IP Addresses](BackTracking/Generate%20Valid%20IP%20Addresses.md) | O(3 ^ 4) = O(1) | O(1) |
| 5 | [N-Queens Problem](BackTracking/N-Queens%20Problem.md) | O(n!) | O(n*n) |
| 6 | [Palindrome Partitioning](BackTracking/Palindrome%20Partitioning.md) | O(n * 2^n) | O(2^n) |
| 7 | [Permutations of a String](BackTracking/Permutations%20of%20a%20String.md) | O(n!) | O(n) -> for string and map |
| 8 | [Rat in a Maze](BackTracking/Rat%20in%20a%20Maze.md) | O(4 ^(n*n)) | O(n^2) -> created a matrix visit |
| 9 | [Solve a Sudoku](BackTracking/Solve%20a%20Sudoku.md) | O(9^81) | O(9*9) -> Stack space |
| 10 | [Subset Sums](BackTracking/Subset%20Sums.md) | O(2^n) | O(n) |
| 11 | [Tower of Hanoi](BackTracking/Tower%20of%20Hanoi.md) | O(2^n) | O(n) -> stack space |
| 12 | [Word Break (All Sentences)](BackTracking/Word%20Break%20%28All%20Sentences%29.md) | Not noted | Not noted |
| 13 | [Word Search in a Matrix](BackTracking/Word%20Search%20in%20a%20Matrix.md) | O(n * m * 3^k) | O(n*m) |

## Greedy

| # | Problem | Time | Space |
|---|---|---|---|
| 1 | [Activity Selection](Greedy/Activity%20Selection.md) | n*log n | n |
| 2 | [Fractional Knapsack](Greedy/Fractional%20Knapsack.md) | O(n*log n) | O(n) |
| 3 | [Gas Station](Greedy/Gas%20Station.md) | O(n) | O(1) |
| 4 | [Huffman Encoding](Greedy/Huffman%20Encoding.md) | O(n * log n) | O(n) |
| 5 | [Job Sequencing Problem](Greedy/Job%20Sequencing%20Problem.md) | O(n log n) | O(n) |

## Heap

| # | Problem | Time | Space |
|---|---|---|---|
| 1 | [Find Median in a Stream](Heap/Find%20Median%20in%20a%20Stream.md) | O(n * log n) | O(n) |
| 2 | [Implement Min Heap](Heap/Implement%20Min%20Heap.md) | O(log(n)) for each insert, delete, extractMin operation | O(n) -> number of elements |
| 3 | [Kth Smallest Element in a Sorted Matrix](Heap/Kth%20Smallest%20Element%20in%20a%20Sorted%20Matrix.md) | n * log(max element - min element) | O(1) |
| 4 | [Merge K Sorted Arrays](Heap/Merge%20K%20Sorted%20Arrays.md) | n * m * log n, n = row, m = col | O(n), n = number of rows in the matrix |
| 5 | [Rearrange Characters](Heap/Rearrange%20Characters.md) | O(k*log k + n) | O(k) -> k = size of priority queue |
| 6 | [Sort a Nearly Sorted Array](Heap/Sort%20a%20Nearly%20Sorted%20Array.md) | O(n * log k) | O(k) |
| 7 | [Top K Frequent Elements](Heap/Top%20K%20Frequent%20Elements.md) | O(n + klog k) | k |

## LinkedList

| # | Problem | Time | Space |
|---|---|---|---|
| 1 | [Add Two Numbers as Linked Lists](LinkedList/Add%20Two%20Numbers%20as%20Linked%20Lists.md) | O(m + n) | O(max(m, n)) |
| 2 | [Flatten a Linked List](LinkedList/Flatten%20a%20Linked%20List.md) | O(m * n * log m) | O(m) |
| 3 | [Intersection of Y-Shaped Lists](LinkedList/Intersection%20of%20Y-Shaped%20Lists.md) | O(m+n) | O(1) |
| 4 | [LRU Cache (Hard)](LinkedList/LRU%20Cache.md) | O(1) | Not noted |
| 5 | [Palindrome Linked List](LinkedList/Palindrome%20Linked%20List.md) | O(n) | O(1) |
| 6 | [Remove Loop in a Linked List](LinkedList/Remove%20Loop%20in%20a%20Linked%20List.md) | O(n) | O(1) |
| 7 | [Reverse Linked List in Groups of K (Medium)](LinkedList/Reverse%20Linked%20List%20in%20Groups%20of%20K.md) | O(n) | O(1) |
| 8 | [Rotate a Linked List](LinkedList/Rotate%20a%20Linked%20List.md) | O(n) | O(1) |

## Stack

| # | Problem | Time | Space |
|---|---|---|---|
| 1 | [Implement K Stacks in an Array](Stack/Implement%20K%20Stacks%20in%20an%20Array.md) | O(1) | O(n) -> stack Space |
| 2 | [Largest Rectangle in a Histogram](Stack/Largest%20Rectangle%20in%20a%20Histogram.md) | O(n) | O(n) |
| 3 | [Longest Valid Parentheses](Stack/Longest%20Valid%20Parentheses.md) | O(n) | O(n) |
| 4 | [Maximum of Minimum for Every Window Size](Stack/Maximum%20of%20Minimum%20for%20Every%20Window%20Size.md) | O(n^2) | O(n) |
| 5 | [Parenthesis Checker](Stack/Parenthesis%20Checker.md) | O(n) | O(n) [worst case] -> Stack space |
| 6 | [Sort a Stack](Stack/Sort%20a%20Stack.md) | O(n^2) | O(n) - Stack space for recursive call |
| 7 | [The Celebrity Problem](Stack/The%20Celebrity%20Problem.md) | O(n) | O(1) |

## Tree

| # | Problem | Time | Space |
|---|---|---|---|
| 1 | [Binary Tree to Doubly Linked List](Tree/Binary%20Tree%20to%20Doubly%20Linked%20List.md) | O(n) | O(1) |
| 2 | [Bottom View of a Binary Tree](Tree/Bottom%20View%20of%20a%20Binary%20Tree.md) | O(n) | O(n) |
| 3 | [Boundary Traversal of a Binary Tree](Tree/Boundary%20Traversal%20of%20a%20Binary%20Tree.md) | Not noted | Not noted |
| 4 | [Check for a Balanced Binary Tree](Tree/Check%20for%20a%20Balanced%20Binary%20Tree.md) | O(n) | O(h) |
| 5 | [Connect Nodes at the Same Level](Tree/Connect%20Nodes%20at%20the%20Same%20Level.md) | Not noted | Not noted |
| 6 | [Construct Binary Tree from Inorder and Preorder](Tree/Construct%20Binary%20Tree%20from%20Inorder%20and%20Preorder.md) | O(n^2) | O(n) |
| 7 | [Diagonal Traversal](Tree/Diagonal%20Traversal.md) | Not noted | Not noted |
| 8 | [Diameter of a Binary Tree](Tree/Diameter%20of%20a%20Binary%20Tree.md) | Not noted | Not noted |
| 9 | [Inorder Traversal (Morris)](Tree/Inorder%20Traversal%20%28Morris%29.md) | O(n) | O(1) |
| 10 | [Lowest Common Ancestor in a Binary Tree](Tree/Lowest%20Common%20Ancestor%20in%20a%20Binary%20Tree.md) | Not noted | Not noted |
| 11 | [Maximum Path Sum Between Any Two Nodes](Tree/Maximum%20Path%20Sum%20Between%20Any%20Two%20Nodes.md) | Not noted | Not noted |
| 12 | [Maximum Path Sum Between Two Leaf Nodes](Tree/Maximum%20Path%20Sum%20Between%20Two%20Leaf%20Nodes.md) | Not noted | Not noted |
| 13 | [Preorder Traversal (Morris)](Tree/Preorder%20Traversal%20%28Morris%29.md) | Not noted | Not noted |
| 14 | [Serialize and Deserialize a Binary Tree](Tree/Serialize%20and%20Deserialize%20a%20Binary%20Tree.md) | Not noted | Not noted |
| 15 | [Top View of a Binary Tree](Tree/Top%20View%20of%20a%20Binary%20Tree.md) | O(n) | O(n) |
| 16 | [Vertical Traversal of a Binary Tree](Tree/Vertical%20Traversal%20of%20a%20Binary%20Tree.md) | Not noted | Not noted |
