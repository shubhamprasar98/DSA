# The Celebrity Problem

**Topic:** Stack

## Problem

A celebrity is a person who is known to all but does not know anyone at a party. A party is being organized by some people. A square matrix mat[][] of size n*n is used to represent people at the party such that if an element of row i and column j is set to 1 it means ith person knows jth person. You need to return the index of the celebrity in the party, if the celebrity does not exist, return -1.  

Note: Follow 0-based indexing.  

**Examples:**
```
Input: mat[][] = [[1, 1, 0],
                [0, 1, 0],
                [0, 1, 1]]
Output: 1
Explanation: 0th and 2nd person both know 1st person and 1st person does not know anyone. Therefore, 1 is the celebrity person.
```

## Approach

Two Pointer  

## Complexity

- **Time:** O(n)
- **Space:** O(1)

## Code

```java
class Solution {
    public int celebrity(int mat[][]) {

        int n = mat.length;

        int i = 0;
        int j = n-1;

        while(i < j) {
            if(mat[i][j] == 1) i++;
            else j--;
        }

        int c = i;

        for(i = 0; i < n; i++) {
            if(i == c) continue;
            if(mat[c][i] == 1 || mat[i][c] == 0 return -1;
        }

        return c;

    }
}
```
