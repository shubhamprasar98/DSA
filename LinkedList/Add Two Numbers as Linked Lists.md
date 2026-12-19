# Add Two Numbers as Linked Lists

**Topic:** LinkedList

## Problem

You are given the heads of two linked lists, each representing a non-negative number with one digit per node and the most significant digit first. The lists may have leading zeros. Return the head of a linked list representing the sum of the two numbers, with no leading zeros.  

**Examples:**
```
Input: head1 = 4 -> 5, head2 = 3 -> 4 -> 5
Output: 3 -> 9 -> 0
Explanation: 45 + 345 = 390

Input: head1 = 0 -> 0 -> 6 -> 3, head2 = 0 -> 7
Output: 7 -> 0
Explanation: 63 + 7 = 70
```

## Complexity

- **Time:** O(m + n)
- **Space:** O(max(m, n))

## Code

```java
class Solution {
    public Node addTwoLists(Node head1, Node head2) {
        // code here

        if(head1 == null) return head2;
        if(head2 == null) return head1;

        Node rev1 = removeStartingZerosAndReverse(head1);
        Node rev2 = removeStartingZerosAndReverse(head2);

        int carry = 0;

        Node head = null;

        while(rev1 != null && rev2 != null) {

            int data = rev1.data + rev2.data + carry;

            int num = data %  10;
            carry = data / 10;

            Node node = new Node(num);
            node.next = head;
            head = node;
            rev1 = rev1.next;
            rev2 = rev2.next;

        }

        while(rev1 != null) {

            int data = rev1.data + carry;

            int num = data %  10;
            carry = data / 10;

            Node node = new Node(num);
            node.next = head;
            head = node;
            rev1 = rev1.next;

        }

        while(rev2 != null) {

            int data = rev2.data + carry;

            int num = data %  10;
            carry = data / 10;

            Node node = new Node(num);
            node.next = head;
            head = node;
            rev2= rev2.next;

        }

        if(carry != 0) {
            Node node = new Node(carry);
            node.next = head;
            head = node;
        }

         return head;
    }

    private Node removeStartingZerosAndReverse(Node head) {

        while(head != null) {
            if(head.data != 0) {
                break;
            }
            head = head.next;
        }

        if(head == null || head.next == null) return head;

        Node curr = head;
        Node prev = null;

        while(curr != null) {
            Node next = curr.next;
            curr.next = prev;
            prev = curr;
            curr = next;
        }

        return prev;
    }
}
```
