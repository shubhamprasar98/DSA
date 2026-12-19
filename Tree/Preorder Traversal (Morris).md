# Preorder Traversal (Morris)

**Topic:** Tree

## Problem

Given the root of a binary tree, return its preorder traversal (root, left, right) without recursion and without a stack, using O(1) extra space (Morris traversal).  

**Examples:**
```
Input:      1
           / \
          2   3
         / \
        4   5
Output: [1, 2, 4, 5, 3]
```

## Complexity

- **Time:** Not noted
- **Space:** Not noted

## Code

```java
class Solution {
    public ArrayList<Integer> preOrder(Node root) {

        ArrayList<Integer> ans = new ArrayList<>();

        Node curr = root;

        while(curr != null) {

            if(curr.left == null) {
                ans.add(curr.data);
                curr = curr.right;
            }

            else{
                Node prev = curr.left;

                while(prev.right != null && prev.right != curr) {
                    prev = prev.right;
                }

                if(prev.right == null) {
                    ans.add(curr.data);
                    prev.right = curr;
                    curr = curr.left;
                }
                else{
                    prev.right = null;
                    curr = curr.right;
                }
            }
        }
        return ans;
    }
}
```
