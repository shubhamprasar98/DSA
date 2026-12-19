# Sort a Nearly Sorted Array

**Topic:** Heap

## Problem

Given an array arr[], where each element is at most k positions away from its correct position in the sorted order.  
Your task is to restore the sorted order of arr[] by rearranging the elements in place.  

Note: Don't use any sort() method.  

**Examples:**
```
Input: arr[] = [2, 3, 1, 4], k = 2
Output: [1, 2, 3, 4]
Explanation: All elements are at most k = 2 positions away from their correct positions.
Element 1 moves from index 2 to 0
Element 2 moves from index 0 to 1
Element 3 moves from index 1 to 2
Element 4 stays at index 3
```

## Approach

Min-Heap (PriorityQueue)  

## Complexity

- **Time:** O(n * log k)
- **Space:** O(k)

## Code

```java
class Solution {
    public void nearlySorted(int[] arr, int k) {

        if(k <= 0) return;

        PriorityQueue<Integer> pq = new PriorityQueue<>();

        for(int i = 0; i < k; i++) {
            pq.offer(arr[i]);
        }

        int j= 0;
        int i = k;

        while(i < arr.length) {
            pq.offer(arr[i++]);
            arr[j++] = pq.poll();
        }

        while(!pq.isEmpty()) {
            arr[j++] = pq.poll();
        }
    }
}
```
