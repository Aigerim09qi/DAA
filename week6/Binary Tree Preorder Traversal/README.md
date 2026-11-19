# Binary Tree Preorder Traversal

## 1. Problem
Traverse a binary tree in preorder (`current node -> left -> right`) and return the values of its nodes as a list.

## 2. Approach
I record node.val first, then recursively traverse node.left, followed by node.right.

Trace: For [1, null, 2, 3]:

Add 1 -> preorder(null) -> preorder(2) -> add 2 -> preorder(3) -> add 3 -> preorder(null) -> preorder(null).

Output: [1, 2, 3].

Challenges & Failed Attempts: Preorder felt more direct than inorder because the value is added right on entry. The main pitfall to watch for is accidentally swapping the order of the left and right calls.

## 3. Time Complexity
Time Complexity: $O(n)$

Each of the $n$ nodes is visited once, and adding to an `ArrayList` takes $O(1)$ amortized time.

Space Complexity: $O(h)$ for the recursion call stack ($O(n)$ in the worst case for a skewed tree, and $O(\log n)$ for a balanced tree), plus $O(n)$ for the output list.

## 4. Reflection / Improvement
This is very easy to write iteratively with a stack: pop a node, record its value, push right first, then push left so left is processed next.