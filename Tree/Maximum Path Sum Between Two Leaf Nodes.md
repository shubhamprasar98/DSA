# Maximum Path Sum Between Two Leaf Nodes

**Topic:** Tree

## Problem

Given the root of a binary tree in which node values can be negative, find the maximum sum of a path that starts at one leaf node and ends at another leaf node. If the tree has only one leaf (for example a skewed tree), return the maximum sum of the path from the root down to that leaf.  

**Examples:**
```
Input:       -15
            /    \
           5      6
          / \    / \
        -8   1  3   9
        / \           \
       2  -3           0
                      / \
                     4  -1
                     /
                    10
Output: 27
Explanation: The path 3 -> 6 -> 9 -> 0 -> 4 -> 10 has the maximum sum, 27.
```

## Complexity

- **Time:** Not noted
- **Space:** Not noted

## Code

```java
class Solution {
    int maxPathSum(Node root) {
        // code here
        if(root == null) return 0;

        int[] sum = new int[1];

        sum[0] = Integer.MIN_VALUE;

        int val = f(root, sum);

        if(sum[0] == Integer.MIN_VALUE) return val;

        return sum[0];

    }

    private int f(Node root, int[] sum) {

        if(root == null) return 0;

        int leftSum = f(root.left, sum);
        int rightSum = f(root.right, sum);

        if(root.left != null && root.right != null) {

            int total = leftSum + rightSum + root.data;

            sum[0] = Math.max(total, sum[0]);

            return Math.max(leftSum, rightSum) + root.data;

        }

        return root.data + ((root.left == null) ? rightSum : leftSum);
    }
}
```
