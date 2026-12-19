# Palindrome Linked List

**Topic:** LinkedList

## Problem

Given the head of a singly linked list of integers, return true if the list reads the same forwards and backwards, otherwise return false. Try to do it in O(n) time and O(1) extra space.  

**Examples:**
```
Input: 1 -> 2 -> 1 -> 1 -> 2 -> 1
Output: true

Input: 10 -> 20 -> 30 -> 40 -> 50
Output: false
```

## Complexity

- **Time:** O(n)
- **Space:** O(1)

## Code

```java
class Solution {
    public boolean isPalindrome(Node head) {
        if(head == null || head.next == null) return true;

        Node slow = head;
        Node fast = head;

        while(fast.next != null && fast.next.next!= null) {
            slow = slow.next;
            fast = fast.next.next;
        }

        Node head1 = reverse(slow.next);
        slow.next = null;

        return isSame(head, head1);

    }

    Node reverse(Node head) {

        if(head == null || head.next == null) return head;

        Node prev = null;

        while(head != null) {
            Node next = head.next;
            head.next = prev;
            prev = head;
            head = next;
        }

        return prev;
    }

    boolean isSame(Node head1, Node head2) {

        while(head1 != null && head2!= null) {
            if(head1.data != head2.data) return false;

            head1 = head1.next;
            head2 = head2.next;
        }

        return true;
    }
}
```
