# Gas Station

**Topic:** Greedy

## Problem

There are n gas stations along a circular tour. You are given two integer arrays gas[]  
and cost[], where gas[i] is the amount of gas available at station i and cost[i] is the  
gas needed to travel from station i to station (i+1).  
You have a car with an unlimited gas tank and start with an empty tank at some station.  
Your task is to return the index of the starting station if it is possible to travel once  
around the circular route in a clockwise direction without running out of gas at any station;  
otherwise, return -1.  

## Complexity

- **Time:** O(n)
- **Space:** O(1)

## Code

```java
class Solution {
    public int startStation(int[] gas, int[] cost) {

        int totalGas = 0;
        int currGas = 0;
        int index = -1;

        for(int i = 0; i < gas.length; i++) {

            totalGas += gas[i] - cost[i];

            currGas += gas[i] - cost[i];

            if(currGas < 0) {
                currGas = 0;
                index = i;
            }
        }

        if(totalGas < 0){
            return -1;
        }

        return index+1;
    }
}
```
