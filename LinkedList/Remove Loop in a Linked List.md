# Remove Loop in a Linked List

**Topic:** LinkedList

## Problem

Given the head of a singly linked list that may contain a loop (the last node points back to some node in the list), remove the loop in place by setting the next pointer of the last node of the loop to null. If there is no loop, leave the list unchanged.  

**Examples:**
```
Input: 1 -> 3 -> 4, and the last node (4) points back to node 3
Output: 1 -> 3 -> 4 -> null

Input: 1 -> 8 -> 3 -> 4, no loop
Output: unchanged
```

## Approach

Floyd cycle detection  

## Complexity

- **Time:** O(n)
- **Space:** O(1)

## Code

```java
class Solution {
    public static void removeLoop(Node head) {

        if(head == null) return;

        Node slow = head;
        Node fast = head;
        Node prev = null;

        while(fast.next != null && fast.next.next != null) {

            slow = slow.next;
            prev = fast.next;
            fast = fast.next.next;

            if(slow == fast){
                break;
            }

        }

        if(slow == fast) {

            slow = head;

            if(slow == fast) {
                prev.next = null;
                return;
            }

            while(slow.next != fast.next) {
                slow = slow.next;
                fast = fast.next;
            }

            fast.next = null;

        }
    }
}
```
