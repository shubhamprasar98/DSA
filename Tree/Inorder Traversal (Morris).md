# Inorder Traversal (Morris)

**Topic:** Tree

## Problem

Given the root of a binary tree, return its inorder traversal (left, root, right) without recursion and without a stack, using O(1) extra space (Morris traversal).  

**Examples:**
```
Input:      1
           / \
          2   3
         / \
        4   5
Output: [4, 2, 5, 1, 3]
```

## Complexity

- **Time:** O(n)
- **Space:** O(1)

## Code

```java
class Solution {
    public ArrayList<Integer> inOrder(Node root) {

        ArrayList<Integer> ans = new ArrayList<>();

        Node curr = root;

        while(curr != null) {

            if(curr.left == null) {
                ans.add(curr.data);
                curr = curr.right;
            }

            else{

                Node preprocessor = curr.left;

                while(preprocessor.right != null && preprocessor.right != curr) {
                    preprocessor = preprocessor.right;
                }

                if(preprocessor.right == null) {
                    preprocessor.right = curr;
                    curr = curr.left;
                }

                else{
                    preprocessor.right = null;
                    ans.add(curr.data);
                    curr = curr.right;
                }
            }

        }

        return ans;

    }
}
```
