# Rearrange Characters

**Topic:** Heap

## Problem

Given a string s with repeated characters, the task is to rearrange characters in a string such that no two adjacent characters are the same.  
Note: The string has only lowercase English alphabets and it can have multiple solutions. Return any one of them. If there is no possible solution, then print empty string ("").  

## Approach

Priority Queue  

## Complexity

- **Time:** O(k*log k + n)
- **Space:** O(k) -> k = size of priority queue

## Code

```java
class Solution {
    public static String rearrangeString(String s) {
        // code here

        int n = s.length();
        Map<Character, Integer> map = new HashMap<>();

        for(char ch : s.toCharArray()) {

            map.put(ch, map.getOrDefault(ch, 0) + 1);

        }

        Queue<Map.Entry<Character, Integer>> pq = new PriorityQueue<>((a, b) -> b.getValue() - a.getValue());

        pq.addAll(map.entrySet());

        if(pq.peek().getValue() > ((n + 1) / 2)) return "";

        char[] ch = new char[n];
        int i = 0;

        while(!pq.isEmpty()) {

            Map.Entry<Character, Integer> poll = pq.poll();
            int val = poll.getValue();
            char key = poll.getKey();

           for(int k = 0 ; k < val; k++) {
               if(i >= n) i = 1;

               ch[i] = key;
               i += 2;
           }

        }

        return new String(ch);

    }
}
```
