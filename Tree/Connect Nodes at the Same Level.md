# Connect Nodes at the Same Level

**Topic:** Tree

## Problem

Given the root of a binary tree, connect all nodes at the same level using an additional nextRight pointer for each node. Initially, all nextRight pointers contain garbage values (or null). Your function should set each node’s nextRight pointer to point to its immediate neighbor on the same level.  
The driver code will print the level-order traversal .  

## Complexity

- **Time:** Not noted
- **Space:** Not noted

## Code

```java
class Solution {
    public Node connect(Node root) {

        if(root == null) return null;

        Queue<Node> q = new LinkedList<>();

        q.offer(root);

        while(!q.isEmpty()) {

            int size = q.size();

            while(size > 0) {

                Node node = q.poll();
                size--;

                if(size > 0) node.nextRight = q.peek();

                if(node.left != null) q.offer(node.left);
                if(node.right != null) q.offer(node.right);
            }
        }

        return root;
    }
}
```
