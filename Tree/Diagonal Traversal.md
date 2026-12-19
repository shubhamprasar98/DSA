# Diagonal Traversal

**Topic:** Tree

## Problem

Given the root of a binary tree, return its diagonal traversal. Nodes reached by following right pointers from a node lie on the same diagonal as that node; going to a left child moves to the next diagonal. Print the diagonals one after another, starting from the one that holds the root, with nodes of a diagonal in top-to-bottom order.  

**Examples:**
```
Input:        8
            /   \
           3     10
          / \      \
         1   6      14
            / \    /
           4   7  13
Output: [8, 10, 14, 3, 6, 7, 13, 1, 4]
```

## Complexity

- **Time:** Not noted
- **Space:** Not noted

## Code

```java
class Tree {
    public ArrayList<Integer> diagonal(Node root) {

        ArrayList<Integer> al = new ArrayList<>();

        Deque<Node> q = new LinkedList<>();

        q.offer(root);

        while(!q.isEmpty()) {
            Node node = q.poll();

            al.add(node.data);

            if(node.right != null) q.offerFirst(node.right);
            if(node.left != null) q.offer(node.left);
        }

        return al;

    }
}
```
