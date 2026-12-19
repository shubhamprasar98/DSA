# Tower of Hanoi

**Topic:** BackTracking

## Problem

You are given n disks placed on a starting rod (from), with the smallest disk on top and the largest at the bottom. There are three rods: the starting rod(from), the target rod (to), and an auxiliary rod (aux).  
You have to calculate the minimum number of moves required to transfer all n disks from the starting rod to the target rod, following these rules:  
      1. Only one disk can be moved at a time.  
      2. A disk can only be placed on top of a larger disk or on an empty rod.  
Return the minimum number of moves needed to complete the task.  

## Approach

Intuition:  
A - From  
B - Helper  
C - Target  
Step 1: Move n-1 disks from A -> B  
Step 2: Move last bigger disk from A -> C  
Step 3: Move left n-1 disks from B -> C  

Recursion  

## Complexity

- **Time:** O(2^n)
- **Space:** O(n) -> stack space

## Code

```java
class Solution {
    public int towerOfHanoi(int n, int from, int to, int aux) {

        if(n == 0 || n == 1) return n;

        return towerOfHanoi(n-1, from, aux, to) + 1 + towerOfHanoi(n-1, aux, to, from);

    }
}
```
