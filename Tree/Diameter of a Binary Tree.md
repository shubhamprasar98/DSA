# Diameter of a Binary Tree

**Topic:** Tree

## Problem

Given the root of a binary tree, your task is to find the diameter of the binary tree.  

The diameter (also called the width) of a binary tree is defined as the number of edges on the longest path between any two leaf nodes. Note that this path may or may not pass through the root of the tree.  

## Complexity

- **Time:** Not noted
- **Space:** Not noted

## Code

```java
class Solution {
    public int diameter(Node root) {

        if(root == null) return 0;

        int[] maxi = new int[1];

        height(root, maxi);

        return maxi[0];
    }

    private int height(Node root, int[] maxi) {

        if(root == null) return 0;

        int h1 = (root.left != null) ? height(root.left, maxi) + 1 : 0;
        int h2 = (root.right != null) ?  height(root.right, maxi) + 1 : 0;

        maxi[0] = Math.max(maxi[0], h1+h2);

        return Math.max(h1, h2);

    }
}
```
