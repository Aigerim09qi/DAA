# Merge Two Binary Trees

## 1. Problem
Merge two binary trees into one new tree: when two nodes overlap at the same position, sum their values; if only one node exists at a position, keep that node.

## 2. Approach
If `root1 == null`, I return `root2`; if `root2 == null`, I return `root1`. When both nodes are non-null, I create a new `TreeNode(root1.val + root2.val)` and recursively set its `left` and `right` children by merging the corresponding subtrees.

### Written Trace
Suppose `t1 = [1, 3, 2, 5]` and `t2 = [2, 1, 3, null, 4, null, 7]`:
- Roots `1` and `2` both exist -> create node with value `1 + 2 = 3`.
- Left children `3` and `1` both exist -> create node with value `3 + 1 = 4`.
- Right children `2` and `3` both exist -> create node with value `2 + 3 = 5`.
- Where one child is `null` and the other is non-null (like `4` or `7`), the non-null branch is returned directly.

### Challenges and Failed Attempts
- **Writing repetitive `if-else` branches for every `null` pair:** Early on, I tried writing separate branches for `root1 == null && root2 == null`, `root1 == null`, and `root2 == null`.
- **Simplifying with two early guards:** Returning `root2` when `root1 == null` and returning `root1` when `root2 == null` already handles single-null and double-null cases cleanly in two lines.

## 3. Time Complexity
Time Complexity: $O(\min(n, m))$

We only sum and create new nodes where both trees overlap; if one tree is `null` at a position, we return the other branch directly without traversing the rest of it. (In terms of total nodes across both trees, it is bounded by $O(n + m)$.)

Space Complexity: $O(h)$ for the recursion call stack over the overlapping depth, plus space for the newly created nodes.

## 4. Reflection / Improvement
Building a new tree leaves the input trees untouched, which is safe and clean. If in-place modification were allowed to save node allocations, I could add root2.val directly into root1 when both nodes are present.