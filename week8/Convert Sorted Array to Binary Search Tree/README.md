# Convert Sorted Array to Binary Search Tree

## 1. Problem
Given a sorted integer array `nums`, convert it into a height-balanced BST.

## 2. Approach
Since the array is sorted, picking the middle element as the root splits the remaining elements evenly between left and right subtrees:
- If `left > right`, return `null`.
- Find `mid = left + (right - left) / 2` and create `new TreeNode(nums[mid])`.
- Recursively build `left` subtree from `[left, mid - 1]` and `right` subtree from `[mid + 1, right]`.

**Trace Example (`nums = [-10, -3, 0, 5, 9]`)**:
1. Range `0..4`: `mid = 2` -> root is `0`.
2. Left range `0..1`: `mid = 0` -> node `-10`, with right child `-3` (`mid = 1`).
3. Right range `3..4`: `mid = 3` -> node `5`, with right child `9` (`mid = 4`).
4. Result: balanced tree rooted at `0`.

**Challenges:**
Inserting elements from index `0` to `n - 1` one by one created a straight line (skewed tree) instead of a balanced one. Using `left + (right - left) / 2` also prevented integer overflow for large indices.

## 3. Complexity
- **Time Complexity:** `O(n)` — every element in `nums` is visited once to create a node.
- **Space Complexity:** `O(log n)` auxiliary stack space because the tree splits in half at every step (or `O(n)` including the output tree).

## 4. Reflection / Improvement
- **More efficient approach?** No, `O(n)` time is optimal since every number must become a tree node.
