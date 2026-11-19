# Binary Tree Paths

## 1. Problem
Return all root-to-leaf paths in a binary tree as strings formatted as `"node1->node2->..."`.

## 2. Approach
I start at the root with String.valueOf(root.val). In dfs, if the current node is a leaf (left == null && right == null), I add currentPath to paths. Otherwise, I recurse into whichever children exist (left != null / right != null), appending "->" + child.val.

Trace: For [1, 2, 3, null, 5]:

Start "1" -> "1->2" -> "1->2->5" (leaf, added).

Back to "1" -> "1->3" (leaf, added).

Output: ["1->2->5", "1->3"].

Challenges & Failed Attempts: Early on, I added currentPath when reaching node == null, which produced duplicate entries for the same path from the left and right null children. Checking for leaves and only recursing on non-null children solved that.
### Challenges and Failed Attempts
- **Adding paths at `null` children:** At first, I added `currentPath` when `node == null`, which added the same path twice (once from left `null` and once from right `null`).
- **Checking for leaves instead:** Checking `node.left == null && node.right == null` and only recursing on existing children prevented duplicate paths.

## 3. Time Complexity
Time Complexity: $O(n)$

Each node is visited once, though building strings along paths with `+` can add up to $O(n^2)$ work in the worst case when there are many long paths.

Space Complexity: $O(h)$ for the recursion call stack ($O(n)$ worst case, $O(\log n)$ balanced), plus space required to store all output path strings.

## 4. Reflection / Improvement
Using a StringBuilder and resetting its length (sb.setLength(len)) after each recursive call avoids creating intermediate String objects on every branch.