# Rotate a Linked List

**Topic:** LinkedList

## Problem

Given the head of a singly linked list and an integer k, rotate the list to the left k times (each rotation moves the first node to the end) and return the new head. k can be larger than the length of the list.  

**Examples:**
```
Input: head = 10 -> 20 -> 30 -> 40 -> 50, k = 2
Output: 30 -> 40 -> 50 -> 10 -> 20

Input: head = 1 -> 2 -> 3, k = 4
Output: 2 -> 3 -> 1
```

## Complexity

- **Time:** O(n)
- **Space:** O(1)

## Code

```java
class Solution {
    public Node rotate(Node head, int k) {
        if(head == null || head.next == null || k == 0) return head;

        Node curr = head;
        int cnt = 0;
        Node last = null;
        while(curr != null) {
            cnt++;
            last = curr;
            curr = curr.next;

        }

        int times = k % cnt;

        if(times == 0) return head;

        cnt = 0;
        curr = head;
        Node prev = head;
        while(cnt < times) {
            cnt++;
            prev = curr;
            curr = curr.next;
        }

        prev.next = null;
        last.next = head;

        //head = curr;

        return curr;

    }
}
```
