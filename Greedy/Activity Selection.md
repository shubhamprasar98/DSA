# Activity Selection

**Topic:** Greedy

## Problem

You are given a set of activities, each with a start time and a finish time, represented by the arrays start[] and finish[], respectively. A single person can perform only one activity at a time, meaning no two activities can overlap. Your task is to determine the maximum number of activities that a person can complete in a day.  

**Examples:**
```
Input: start[] = [1, 3, 0, 5, 8, 5], finish[] = [2, 4, 6, 7, 9, 9]
Output: 4
Explanation: A person can perform at most four activities. The maximum set of activities that can be executed is {0, 1, 3, 4}
```

## Complexity

- **Time:** n*log n
- **Space:** n

## Code

```java
class Solution {
    public int activitySelection(int[] start, int[] finish) {

        Queue<int[]> pq = new PriorityQueue<>((a,b) -> a[1]-b[1]);

        for(int i = 0; i < start.length; i++) {
            pq.offer(new int[]{start[i], finish[i]});
        }

        int cnt = 0;

        int end = -1;

        while(!pq.isEmpty()) {

            int[] poll = pq.poll();

            if(end < poll[0]) {
                cnt++;
                end = poll[1];
            }
        }

        return cnt;

    }
}
```
