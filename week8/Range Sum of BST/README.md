# Range Sum of BST

## 1. Problem
Given the root of a BST and two numbers `low` and `high`, return the sum of all node values between `low` and `high` (inclusive).

## 2. Approach
I used recursion (DFS) and skipped branches that couldn't have valid numbers:
- If `root == null`, return `0`.
- If `low <= root.val <= high`, add `root.val` to `sum`.
- Only check `root.left` if `root.val > low`.
- Only check `root.right` if `root.val < high`.

**Trace Example (`root = [10, 5, 15, 3, 7, null, 18]`, `low = 7, high = 15`)**:
1. Visit `10`: in range -> `sum = 10`. Go left and right.
2. Visit `5`: too small (`5 < 7`), skip left (`3`), go right to `7`.
3. Visit `7`: in range -> `sum = 10 + 7 = 17`.
4. Visit `15`: in range -> `sum = 17 + 15 = 32`. Skip right (`18` > `15`).
5. Final answer: `32`.

**Challenges:**
My first idea was traversing the whole tree and summing valid values, which wasted time on out-of-range branches. Adding `root.val > low` and `root.val < high` pruned unnecessary calls.

## 3. Complexity
- **Time Complexity:** `O(n)` worst-case — if all nodes fall inside `[low, high]`, we visit every node once.
- **Space Complexity:** `O(h)` (`O(log n)` balanced, `O(n)` skewed) — used by the recursion call stack.

## 4. Reflection / Improvement
- **More efficient approach?** Big-O stays `O(n)` because all nodes might be in range.
