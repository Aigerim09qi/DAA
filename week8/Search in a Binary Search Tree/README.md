# Search in a Binary Search Tree

## 1. Problem
Given the root of a Binary Search Tree (BST) and a number `val`, find the node with value `val` and return its subtree. If it doesn't exist, return `null`.

## 2. Approach
I used a simple `while` loop starting at `root`. Because left children in a BST are smaller and right children are larger:
- If `current.val == val`, return `current`.
- If `val < current.val`, move left (`current = current.left`).
- If `val > current.val`, move right (`current = current.right`).

**Trace Example (`root = [4, 2, 7, 1, 3]`, `val = 2`)**:
1. Start at `4`: `2 < 4`, go left to `2`.
2. At `2`: `2 == 2`, found! Return node `2` (with children `1` and `3`).

**Challenges:**
At first, I thought about checking every node in the tree, which was slow and ignored BST rules. Using a `while` loop instead of recursion also avoided extra stack memory.

## 3. Complexity
- **Time Complexity:** `O(h)` (`O(log n)` if balanced, `O(n)` if skewed) — we only go down one path, skipping half the tree at each step.
- **Space Complexity:** `O(1)` — we only use one pointer (`current`) and no recursion stack.

## 4. Reflection / Improvement
- **More efficient approach?** No, `O(log n)` time and `O(1)` space is already optimal for a balanced BST.
