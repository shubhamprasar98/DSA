# LRU Cache

**Topic:** LinkedList &nbsp;|&nbsp; **Difficulty:** Hard

## Problem

Design a data structure for a Least Recently Used (LRU) cache with a given capacity. It supports two operations:  
- get(key): return the value stored for key if it exists, otherwise return -1. Reading a key makes it the most recently used.
- put(key, value): insert or update the value for key. If inserting a new key makes the cache exceed its capacity, first remove the least recently used key.

Both operations must run in O(1) average time.  

**Examples:**
```
Input: capacity = 2
put(1, 2), put(2, 3), get(1) -> 2, put(3, 4)  (evicts key 2), get(2) -> -1, get(3) -> 4
```

## Complexity

- **Time:** O(1)
- **Space:** Not noted

## Code

```java
class LRUCache {

    static int capacity;
    static Map<Integer, Node> map;
    static Node head;
    static Node tail;

    LRUCache(int cap) {

        capacity = cap;
        map = new HashMap<>();

        head = new Node(-1, -1);
        tail = new Node(-1, -1);

        head.next = tail;
        tail.prev = head;

    }

    public static int get(int key) {

        if(!map.containsKey(key)) return -1;

        Node node = map.get(key);

        remove(node);
        addFirst(node);

        return node.value;

    }

    public static void put(int key, int value) {

        if(map.containsKey(key)) {
            Node node = map.get(key);

            node.value = value;
            remove(node);
            addFirst(node);
        }

        else {
            if(map.size() == capacity) {
                Node last = tail.prev;
                map.remove(last.key);
                remove(last);
            }

            Node node = new Node(key, value);
            addFirst(node);
            map.put(key, node);
        }
    }

    static void addFirst(Node node){

        node.prev = head;
        node.next = head.next;

        head.next.prev = node;
        head.next = node;
    }

    static void remove(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
}

class Node{

    int key;
    int value;
    Node next;
    Node prev;

    Node(int key, int value){
        this.key = key;
        this.value = value;

    }
}
```
