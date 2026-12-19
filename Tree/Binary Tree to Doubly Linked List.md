# Binary Tree to Doubly Linked List

**Topic:** Tree

## Problem

Given the root of a binary tree, convert it in place into a doubly linked list (DLL). Use the left pointer as prev and the right pointer as next. The order of nodes in the DLL must match the inorder traversal of the tree. Return the head of the DLL (the first node in inorder).  

**Examples:**
```
Input:      10
           /  \
         12    15
        /  \   /
       25  30 36
Output: 25 <-> 12 <-> 30 <-> 10 <-> 36 <-> 15
```

## Approach

Morris Traversal  

## Complexity

- **Time:** O(n)
- **Space:** O(1)

## Code

```java
class Solution {
    Node bToDLL(Node root) {

        if(root == null) return null;

        Node head = null;
        Node tail = null;

        Node curr = root;

        while(curr != null) {

            if(curr.left == null) {

                if(head == null) {
                    head = curr;
                    tail = curr;
                }

                else {
                    tail.right = curr;
                    curr.left = tail;
                    tail = curr;
                }

                curr = curr.right;

            }

            else{

                Node prev = curr.left;

                while(prev.right != null && prev.right != curr) {
                    prev = prev.right;
                }

                if(prev.right == null) {
                    prev.right = curr;
                    curr = curr.left;
                }

                else{
                    tail.right = curr;
                    curr.left = tail;
                    tail = curr;
                    curr = curr.right;
                }
            }
        }

        return head;

    }
}
```
