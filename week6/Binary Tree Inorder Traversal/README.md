# Binary Tree Inorder Traversal

## 1. Problem
Traverse a binary tree in inorder (`left -> current node -> right`) and return the values of its nodes as a list.

## 2. Approach
I use a recursive helper method `inorder(node, result)` that first moves as far left as possible until it hits `null`, records `node.val` in the list, and then explores the right subtree.

### Written Trace
Suppose the tree is `1 -> right: 2 -> left: 3`:
- Call `inorder(1, result)`
    - Recurse left to `inorder(null, result)` -> returns immediately.
    - Add `1` to `result` -> `[1]`.
    - Recurse right to `inorder(2, result)`:
    - Recurse left to `inorder(3, result)`:
    - Recurse left to `inorder(null, result)` -> returns.
    - Add `3` to `result` -> `[1, 3]`.
    - Recurse right to `inorder(null, result)` -> returns.
    - Add `2` to `result` -> `[1, 3, 2]`.
    - Recurse right to `inorder(null, result)` -> returns.
    - Final result: `[1, 3, 2]`.

### Challenges and Failed Attempts
- **Adding the value too early:** At first, I added `node.val` before calling `inorder(node.left, result)`, which gave a preorder sequence instead of inorder.
- **Missing base case:** On an early draft, I forgot `if (node == null) return;`, which caused a `NullPointerException` when trying to access `node.left`.
- **Running locally in IntelliJ IDEA:** Unlike on LeetCode, `TreeNode` is not automatically available in the IDE until defined or imported, so I had to add the `TreeNode` class so the solution compiles cleanly.

## 3. Time Complexity
Time Complexity: $O(n)$

Each of the $n$ nodes in the tree is visited once, and adding an element to an `ArrayList` takes $O(1)$ amortized time.

Space Complexity: $O(h)$ for the recursion call stack ($O(n)$ in the worst case for a skewed tree, and $O(\log n)$ for a balanced tree), plus $O(n)$ to store the output list.

## 4. Reflection / Improvement
- **Is there a more efficient approach?** In terms of time complexity, $O(n)$ is already optimal because every node must be visited to read its value. However, we can improve how call stack memory is handled or avoid recursion.
- **What would you need to change?** I could replace recursion with an iterative traversal using a stack (`Deque<TreeNode>`), or use Morris traversal to walk the tree without an explicit stack or recursion.
- **What complexity could the improved solution achieve?** Iterative stack traversal still uses $O(n)$ time and $O(h)$ auxiliary space, while Morris traversal achieves $O(n)$ time and $O(1)$ auxiliary space (excluding the output list), at the cost of temporarily modifying tree pointers and making the logic harder to read.