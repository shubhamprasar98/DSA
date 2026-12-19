# Check for a Balanced Binary Tree

**Topic:** Tree

## Problem

Given the root of a binary tree, return true if the tree is height-balanced, otherwise return false.  

Note: A binary tree is considered height-balanced if the absolute difference in heights  
of the left and right subtrees is at most 1 for every node in the tree.  

**Examples:**
```
Input:      1
           / \
          2   3
         /
        4
Output: true

Input:      1
           /
          2
         /
        3
Output: false
```

## Complexity

- **Time:** O(n)
- **Space:** O(h)

## Code

```java
class Solution {
    public boolean isBalanced(Node root) {

        if(root == null) return true;

        int h1 = height(root.left);
        int h2 = height(root.right);

        if(h1 == 1000 || h2 == 1000 || Math.abs(h1-h2) > 1) return false;

        return true;

    }

    private int height(Node root) {

        if(root == null) return 0;

        int h1 = height(root.left);
        int h2 = height(root.right);

        int diff = Math.abs(h1-h2);

        if(h1 == 1000 || h2 == 1000 || diff > 1) return 1000;

        return Math.max(h1, h2) + 1;

    }
}
```
