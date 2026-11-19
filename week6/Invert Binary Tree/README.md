# Invert Binary Tree

## 1. Problem
Invert (mirror) a binary tree by swapping the left and right children of every node in the tree.

## 2. Approach
For a non-null node, I save `root.left` in a temporary variable `temp`, set `root.left = invertTree(root.right)`, set `root.right = invertTree(temp)`, and return `root`. If `root == null`, I return `null`.

### Written Trace
Suppose root is `4` with left child `2` and right child `7`:
- Call `invertTree(4)`
    - Save `temp = 2`.
    - Call `invertTree(7)` (swaps `7`'s children) -> assign to `4.left`.
    - Call `invertTree(2)` (`temp`, swaps `2`'s children) -> assign to `4.right`.
    - Return `4`.
- Now `4` has `7` on the left and `2` on the right, and every subtree is mirrored too.

### Challenges and Failed Attempts
- **Overwriting `root.left` before using it:** Initially I wrote `root.left = invertTree(root.right); root.right = invertTree(root.left);` without `temp`. That passed the already-updated `root.left` into the second call, losing the original left subtree.
- **Saving `temp` first:** Storing `TreeNode temp = root.left;` before reassigning fixed the overwrite bug immediately.

## 3. Time Complexity
Time Complexity: $O(n)$

Every node in the tree is visited once to swap its left and right subtrees.

Space Complexity: $O(h)$ for the recursion call stack ($O(n)$ in the worst case for a skewed tree, and $O(\log n)$ for a balanced tree).

## 4. Reflection / Improvement
- **Is there a more efficient approach?** $O(n)$ time is already optimal since every node must be inverted. An iterative queue-based approach avoids recursion.
- **What would you need to change?** I could use a queue (`ArrayDeque<TreeNode>`), pop each node, swap its `left` and `right` pointers directly, and push non-null children into the queue.
- **What complexity could the improved solution achieve?** It achieves the same $O(n)$ time complexity and $O(w)$ space complexity without recursion.