# Binary Tree Postorder Traversal

## 1. Problem
Traverse a binary tree in postorder (`left -> right -> current node`) and return the values of its nodes as a list.

## 2. Approach
I use a recursive helper `postorder(node, result)` that first traverses `node.left`, then traverses `node.right`, and adds `node.val` to `result` only after both subtrees have been processed.

### Written Trace
Suppose the tree is `1 -> right: 2 -> left: 3`:
- Call `postorder(1, result)`
    - Recurse left to `postorder(null, result)` -> returns.
    - Recurse right to `postorder(2, result)`:
    - Recurse left to `postorder(3, result)`:
    - Recurse left to `postorder(null, result)` -> returns.
    - Recurse right to `postorder(null, result)` -> returns.
    - Add `3` to `result` -> `[3]`.
    - Recurse right to `postorder(null, result)` -> returns.
    - Add `2` to `result` -> `[3, 2]`.
    - Add `1` to `result` -> `[3, 2, 1]`.
    - Final result: `[3, 2, 1]`.

### Challenges and Failed Attempts
- **Placing `result.add(node.val)` too early:** Putting the add statement before or between the recursive calls turns it into preorder or inorder instead of postorder.
- **Missing `null` guard:** Skipping `if (node == null) return;` leads to a `NullPointerException`.

## 3. Time Complexity
Time Complexity: $O(n)$

Each of the $n$ nodes is visited once, and appending to an `ArrayList` takes $O(1)$ amortized time.

Space Complexity: $O(h)$ for the recursion call stack ($O(n)$ in the worst case for a skewed tree, and $O(\log n)$ for a balanced tree), plus $O(n)$ for the output list.

## 4. Reflection / Improvement
- **Is there a more efficient approach?** $O(n)$ time is already optimal because every node's value must be read. An iterative approach can avoid recursion.
- **What would you need to change?** I could use a stack to perform a reverse preorder (`root -> right -> left`) and reverse the resulting list at the end, or use a two-stack iterative postorder.
- **What complexity could the improved solution achieve?** Still $O(n)$ time and $O(h)$ auxiliary space (plus $O(n)$ output), without relying on the recursion call stack.