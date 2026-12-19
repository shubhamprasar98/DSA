# Implement Min Heap

**Topic:** Heap

## Problem

A binary heap is a Binary Tree with the following properties:  
1) Its a complete tree (All levels are completely filled except possibly the last level and the last level has all keys as left as possible). This property of Binary Heap makes them suitable to be stored in an array.  

2) A Binary Heap is either Min Heap or Max Heap. In a Min Binary Heap, the key at the root must be minimum among all keys present in Binary Heap. The same property must be recursively true for all nodes in Binary Tree. Max Binary Heap is similar to MinHeap.  

## Complexity

- **Time:** O(log(n)) for each insert, delete, extractMin operation
- **Space:** O(n) -> number of elements

## Code

```java
class MinHeap {
    int[] harr;
    int capacity;
    int heap_size;

    MinHeap(int cap) {
        heap_size = 0;
        capacity = cap;
        harr = new int[cap];
    }

    int parent(int i) { return (i - 1) / 2; }

    int left(int i) { return (2 * i + 1); }

    int right(int i) { return (2 * i + 2); }

    // Function to extract minimum value in heap and then to store
    // next minimum value at first index.
    int extractMin() {
        // Your code here.
        if(heap_size == 0) return -1;

        if(heap_size == 1) {
            heap_size--;
            return harr[0];
        }

        int ele = harr[0];

        harr[0] = harr[--heap_size];

        MinHeapify(0);
        return ele;

    }

    // Function to insert a value in Heap.
    void insertKey(int k) {
        // Your code here.

        if(heap_size == capacity) return;

        decreaseKey(heap_size, k);

        heap_size++;

    }

    // Function to delete a key at ith index.
    void deleteKey(int i) {
        // Your code here.

        if(i >= 0 && i < heap_size) {

            decreaseKey(i, Integer.MIN_VALUE);

            ;
            harr[0] = harr[--heap_size];

            MinHeapify(0);

        }

    }

    void decreaseKey(int i, int new_val) {
        harr[i] = new_val;
        while (i != 0 && harr[parent(i)] > harr[i]) {
            int temp = harr[i];
            harr[i] = harr[parent(i)];
            harr[parent(i)] = temp;
            i = parent(i);
        }
    }

    void MinHeapify(int i) {
        int l = left(i);
        int r = right(i);
        int smallest = i;
        if (l < heap_size && harr[l] < harr[i]) smallest = l;
        if (r < heap_size && harr[r] < harr[smallest]) smallest = r;
        if (smallest != i) {
            int temp = harr[i];
            harr[i] = harr[smallest];
            harr[smallest] = temp;
            MinHeapify(smallest);
        }
    }
}
```
