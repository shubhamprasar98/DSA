# Intersection of Y-Shaped Lists

**Topic:** LinkedList

## Problem

You are given the heads of two non-empty singly linked lists, head1 and head2, that intersect at a certain point. Return that Node where these two linked lists intersect.  

Note: It is guaranteed that the intersected node always exists.  

In the custom input you have to give input for CommonList which pointed at the end of both head1 and head2 to form a Y-shaped linked list.  
**Examples:**
```
Input: head1: 10 -> 15 -> 30, head2: 3 -> 6 -> 9 -> 15 -> 30
Output: 15
Explanation: From the above image, it is clearly seen that the common part is 15 -> 30, whose starting point is 15.
```

## Complexity

- **Time:** O(m+n)
- **Space:** O(1)

## Code

```java
class Solution {
    public Node intersectPoint(Node head1, Node head2) {
        // code here

        Node curr1 = head1;
        Node curr2 = head2;

        Node h1 = head1;
        Node h2 = head2;

        while(curr1 != curr2) {

            if(curr1.next != null) {
                curr1 = curr1.next;
            }
            else{
                curr1 = (h1 == head1)? head2: head1;
                h1 = (h1 == head1)? head2: head1;
            }

            if(curr2.next != null) {
                curr2 = curr2.next;
            }
            else{
                curr2 = (h2 == head1)? head2: head1;
                h2 = (h2 == head1)? head2: head1;
            }

        }

        return curr1;

    }

}
```
