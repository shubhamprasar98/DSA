# Top View of a Binary Tree

**Topic:** Tree

## Problem

Given the root of a binary tree, return its top view: the nodes visible when the tree is seen from above, ordered from the leftmost vertical line to the rightmost. If several nodes share a vertical line, only the one at the smallest depth (the first one met in level order) is visible.  

**Examples:**
```
Input:        1
            /   \
           2     3
          / \   / \
         4   5 6   7
Output: [4, 2, 1, 3, 7]
```

## Complexity

- **Time:** O(n)
- **Space:** O(n)

## Code

```java
class Solution {
    public ArrayList<Integer> topView(Node root) {

        ArrayList<Integer> list = new ArrayList<>();

        if(root == null) return list;

        Map<Integer, Integer> map = new TreeMap<>();

        Queue<Pair> q = new LinkedList<>();

        q.offer(new Pair(0, root));

        while(!q.isEmpty()) {

            Pair p = q.poll();

            Node node = p.node;
            int level = p.level;

            if(!map.containsKey(level)) {
                map.put(level, node.data);
            }

            if(node.left != null) {
                q.offer(new Pair(level-1, node.left));
            }

            if(node.right != null) {
                q.offer(new Pair(level+1, node.right));
            }

        }

        for(Map.Entry<Integer, Integer> m : map.entrySet()) {
            list.add(m.getValue());
        }

        return list;
    }

    class Pair {

        Node node;
        int level;

        Pair(int level, Node node) {
            this.node = node;
            this.level = level;
        }
    }

}
```
