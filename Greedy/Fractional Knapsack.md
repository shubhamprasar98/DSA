# Fractional Knapsack

**Topic:** Greedy

## Problem

Given two arrays, val[] and wt[] , representing the values and weights of items, and an integer capacity representing the maximum weight a knapsack can hold, determine the maximum total value that can be achieved by putting items in the knapsack. You are allowed to break items into fractions if necessary.  
Return the maximum value as a double, rounded to 6 decimal places.  

**Examples:**
```
Input: val[] = [60, 100, 120], wt[] = [10, 20, 30], capacity = 50
Output: 240.000000
Explanation: By taking items of weight 10 and 20 kg and 2/3 fraction of 30 kg. Hence total price will be 60+100+(2/3)(120) = 240
```

## Complexity

- **Time:** O(n*log n)
- **Space:** O(n)

## Code

```java
class Solution {
    public double fractionalKnapsack(int[] val, int[] wt, int capacity) {

        Queue<int[]> pq = new PriorityQueue<>((a,b) -> Double.compare((double) b[0]/b[1],(double) a[0]/a[1]));

        for(int i = 0; i < val.length; i++) {
            pq.add(new int[]{val[i], wt[i]});
        }

        double profit = 0;
        int currCap = 0;
        while(!pq.isEmpty() && currCap < capacity) {

            int[] poll = pq.poll();

            if(currCap + poll[1] <= capacity) {
                currCap += poll[1];
                profit += poll[0];
            }
            else{

                profit += ((capacity - currCap) / (double) poll[1]) * poll[0];
                currCap += poll[1];
            }
        }

        return profit;

    }
}
```
