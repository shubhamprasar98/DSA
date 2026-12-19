# Longest Valid Parentheses

**Topic:** Stack

## Problem

Given a string s consisting only of opening and closing parentheses '(' and ')', find the length of the longest valid (well-formed) parentheses substring.  

Note: The length of the smallest valid substring "()" is 2.  

**Examples:**
```
Input: s = "(()("
Output: 2
Explanation: The longest valid substring is "()". Its length is 2.
```

## Approach

Stack  

## Complexity

- **Time:** O(n)
- **Space:** O(n)

## Code

```java
class Solution {
    public int maxLength(String s) {
        // code here
        Stack<Integer> st = new Stack<>();
        st.push(-1);

        int maxi = 0;

        for(int i = 0; i < s.length(); i++) {

            if(s.charAt(i) == '(') {
                st.push(i);

            }

            else{

                st.pop();

                if(st.empty()) {
                    st.push(i);
                }

                else maxi = Math.max(maxi, i - st.peek());
            }

        }

        return maxi;
    }
}
```
