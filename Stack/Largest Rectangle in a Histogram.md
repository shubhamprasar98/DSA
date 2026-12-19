# Largest Rectangle in a Histogram

**Topic:** Stack

## Problem

You are given a histogram represented by an array arr[ ], where each element of the array denotes the height of the bars in the histogram. All bars have the same width of 1 unit.  

Your task is to find the largest rectangular area possible in the given histogram, where the rectangle can be formed using a number of contiguous bars  

## Approach

Stack  

## Complexity

- **Time:** O(n)
- **Space:** O(n)

## Code

```java
class Solution {
    public static int getMaxArea(int arr[]) {
        // code here

        Stack<Integer> st = new Stack<>();
        int n = arr.length;

        int area = 0;

        for(int i = 0; i < arr.length; i++) {

            while(!st.empty() && arr[i] <= arr[st.peek()]){
                int height = arr[st.pop()];
                int width = (st.empty()) ? i : i - st.peek() - 1;

                area = Math.max(area, height * width);
            }

            st.push(i);

        }

        while(!st.empty()) {

            int height = arr[st.pop()];
            int width = st.empty()?n : n - st.peek() - 1;

            area = Math.max(area, height * width);
        }

        return area;
    }
}
```
