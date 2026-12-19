# Job Sequencing Problem

**Topic:** Greedy

## Problem

You are given two arrays: deadline[], and profit[], which represent a set of jobs, where each job is associated with a deadline, and a profit. Each job takes 1 unit of time to complete, and only one job can be scheduled at a time. You will earn the profit associated with a job only if it is completed by its deadline.  

Your task is to find:  

The maximum number of jobs that can be completed within their deadlines.  
The total maximum profit earned by completing those jobs.  
**Examples:**
```
Input: deadline[] = [4, 1, 1, 1], profit[] = [20, 10, 40, 30]
Output: [2, 60]
Explanation: Job1 and Job3 can be done with maximum profit of 60 (20+40).
```

## Complexity

- **Time:** O(n log n)
- **Space:** O(n)

## Code

```java
class Solution {
    public ArrayList<Integer> jobSequencing(int[] deadline, int[] profit) {

        int count = 0;
        int tot_profit = 0;

        int max = Arrays.stream(deadline).max().getAsInt();

        int[] arr = new int[max];

        Queue<int[]> pq = new PriorityQueue<>((a,b) -> b[1] - a[1]);

        for(int i = 0; i < deadline.length; i++) {
            pq.offer(new int[]{deadline[i], profit[i]});
        }

        while(!pq.isEmpty()) {
            int[] p = pq.poll();

            int ind = p[0]-1;

            while(ind >= 0) {
                if(arr[ind] == 0) {
                    arr[ind] = 1;
                    tot_profit += p[1];
                    count++;
                    break;
                }
                ind--;
            }
        }

        ArrayList<Integer> list = new ArrayList<>();

        list.add(count);
        list.add(tot_profit);

        return list;

    }
}
```
