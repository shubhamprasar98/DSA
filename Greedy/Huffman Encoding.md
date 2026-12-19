# Huffman Encoding

**Topic:** Greedy

## Problem

Given a string S of distinct character of size N and their corresponding frequency f[ ] i.e. character S[i] has f[i] frequency. Your task is to build the Huffman tree print all the huffman codes in preorder traversal of the tree.  
Note: While merging if two nodes have the same value, then the node which occurs at first will be taken on the left of Binary Tree and the other one to the right, otherwise Node with less value will be taken on the left of the subtree and other one to the right.  

## Complexity

- **Time:** O(n * log n)
- **Space:** O(n)

## Code

```java
class Node {
    int data;
    Node left;
    Node right;

    Node(int data) {
        this.data = data;
    }
}
class Solution {
    public ArrayList<String> huffmanCodes(String S, int f[], int N) {

         Queue<Node> pq = new PriorityQueue<>((a,b) -> {
            if(a.data < b.data){
                return -1;
            }
            return 1; });

        for(int i = 0; i < N; i++) {
            pq.offer(new Node(f[i]));
        }

        while(pq.size() >= 2) {

            Node left = pq.poll();
            Node right = pq.poll();

            Node newNode = new Node(left.data + right.data);

            newNode.left = left;
            newNode.right = right;

            pq.offer(newNode);
        }

        Node root = pq.poll();

        ArrayList<String> ans = new ArrayList<>();

        encode(root, ans, "");

        return ans;
    }

    void encode(Node root, ArrayList<String> list, String curr) {

        if(root == null) return;

        if(root.left == null && root.right == null) {
            ans.add(curr);
            return;
        }

        if(root.left != null) encode(root.left, list, curr + "0");
        if(root.right != null) encode(root.right list, curr + "1");
    }
}
```
