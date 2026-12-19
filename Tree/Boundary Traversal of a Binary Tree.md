# Boundary Traversal of a Binary Tree

**Topic:** Tree

## Problem

Given the root of a binary tree, return its boundary traversal in anti-clockwise order, starting from the root:  
1. The root (if it is not a leaf).  
2. The left boundary, top to bottom, without leaf nodes. Go to the left child when there is one, otherwise to the right child.  
3. All leaf nodes, from left to right.  
4. The right boundary, bottom to top, without leaf nodes. Go to the right child when there is one, otherwise to the left child.  

**Examples:**
```
Input:        1
            /   \
           2     3
          / \   / \
         4   5 6   7
            / \
           8   9
Output: [1, 2, 4, 8, 9, 6, 7, 3]
```

## Complexity

- **Time:** Not noted
- **Space:** Not noted

## Code

```java
class Solution {
    ArrayList<Integer> boundaryTraversal(Node root) {

        ArrayList<Integer> ans = new ArrayList<>();

        if(root == null) return ans;

        if(!isLeaf(root)) ans.add(root.data);

        leftNodes(root.left, ans);
        leafNodes(root, ans);
        rightNodes(root.right, ans);

        return ans;
    }

    private void leftNodes(Node root, ArrayList<Integer> list) {
        if(root == null || isLeaf(root)) return;

        list.add(root.data);
        if(root.left != null) {
            leftNodes(root.left, list);
        }
        else{
            leftNodes(root.right, list);
        }

    }

    private void leafNodes(Node root, ArrayList<Integer> list) {
        if(root == null) return;

        if(isLeaf(root)) {
            list.add(root.data);
            return;
        }

        leafNodes(root.left, list);
        leafNodes(root.right, list);
    }

    private boolean isLeaf(Node root) {

        return (root.left == null) && (root.right == null);
    }

    private void rightNodes(Node root, ArrayList<Integer> list) {

        if(root == null || isLeaf(root)) return;

        if(root.right != null) {
            rightNodes(root.right, list);
        }
        else{
            rightNodes(root.left, list);
        }

        list.add(root.data);

    }
}
```
