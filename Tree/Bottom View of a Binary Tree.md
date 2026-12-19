# Bottom View of a Binary Tree

**Topic:** Tree

## Problem

Given the root of a binary tree, return its bottom view: the nodes visible when the tree is seen from below, ordered from the leftmost vertical line to the rightmost. If several nodes share a vertical line, the deepest one is visible; if two are at the same depth, take the one that comes later in level order.  

**Examples:**
```
Input:        20
            /    \
           8      22
          / \       \
         5   3       25
            / \
           10  14
Output: [5, 10, 3, 14, 25]
```

## Approach

DFS  

## Complexity

- **Time:** O(n)
- **Space:** O(n)

## Code

```java
class Solution {
    public ArrayList<Integer> bottomView(Node root) {

        ArrayList<Integer> list = new ArrayList<>();

        if(root == null) return list;

        Map<Integer, int[]> tMap = new TreeMap<>();

        f(root, 0, 0, tMap);

        for(Map.Entry<Integer, int[]> map : tMap.entrySet()) {
            list.add(map.getValue()[1]);
        }

        return list;
    }

    void f(Node node, int lvl, int depth, Map<Integer, int[]> map) {

        if(node == null) return;

        if(!map.containsKey(lvl)) {
            map.put(lvl, new int[]{depth, node.data});

        }
        else {
            if(map.get(lvl)[0] <= depth) {
                map.put(lvl, new int[]{depth, node.data});
            }
        }

        f(node.left, lvl - 1, depth + 1, map);
        f(node.right, lvl + 1, depth + 1, map);
    }
}
```
