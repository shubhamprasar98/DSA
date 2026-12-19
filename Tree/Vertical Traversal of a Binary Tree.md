# Vertical Traversal of a Binary Tree

**Topic:** Tree

## Problem

Given the root of a binary tree, return its vertical order traversal. Give the root a horizontal distance (HD) of 0; a left child has HD - 1 and a right child has HD + 1. Return one list per vertical line, from the leftmost line to the rightmost. Within a line, nodes appear in level order (top to bottom, left to right).  

**Examples:**
```
Input:        1
            /   \
           2     3
          / \   / \
         4   5 6   7
Output: [[4], [2], [1, 5, 6], [3], [7]]
```

## Complexity

- **Time:** Not noted
- **Space:** Not noted

## Code

```java
class Solution {
    public ArrayList<ArrayList<Integer>> verticalOrder(Node root) {
        ArrayList<ArrayList<Integer>> ans = new ArrayList<>();

        Queue<Pair> q = new LinkedList<>();

        Map<Integer, ArrayList<Integer>> map = new TreeMap<>();

        q.offer(new Pair(root, 0));

        while(!q.isEmpty()) {

            int size = q.size();

            while(size > 0) {

                Pair pair = q.poll();

                Node node = pair.node;
                int level = pair.level;

                if(!map.containsKey(level)) {
                    map.put(level, new ArrayList<>());
                }

                map.get(level).add(node.data);

                if(node.left != null) q.offer(new Pair(node.left, level - 1));
                if(node.right != null) q.offer(new Pair(node.right, level + 1));

                size--;
            }

        }

        for(Map.Entry<Integer, ArrayList<Integer>> m : map.entrySet()) {

            ans.add(m.getValue());
        }

        return ans;

    }
}

class Pair {
    Node node;
    int level;

    Pair(Node node, int level) {
        this.node = node;
        this.level = level;
    }
}
```
