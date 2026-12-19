# Lowest Common Ancestor in a Binary Tree

**Topic:** Tree

## Problem

Given the root of a binary tree and two values n1 and n2 that exist in the tree, find their lowest common ancestor (LCA): the deepest node that has both n1 and n2 as descendants. A node counts as a descendant of itself.  

**Examples:**
```
Input:        1
            /   \
           2     3
          / \
         4   5
n1 = 4, n2 = 5
Output: 2

n1 = 4, n2 = 3
Output: 1
```

## Complexity

- **Time:** Not noted
- **Space:** Not noted

## Code

```java
class Solution {
    Node lca(Node root, int n1, int n2) {
        if(root == null) return null;

        if(root.data == n1 || root.data == n2) return root;

        Node left = lca(root.left, n1, n2);
        Node right = lca(root.right, n1, n2);

        if(left == null) return right;
        else if(right == null) return left;

        return root;
    }
}
```
