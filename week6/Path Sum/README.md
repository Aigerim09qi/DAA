# Path Sum

## 1. Problem
Check whether a binary tree has a root-to-leaf path such that adding up all node values along the path equals `targetSum`.

## 2. Approach
At each step, I subtract the current node's value from targetSum. Once I reach a leaf (left == null && right == null), I check if the remaining sum equals node.val.

Trace: For [5, 4, 8, 11, null, 13, 4, 7, 2, null, null, null, 1] and targetSum = 22:

Root 5 -> remaining 17 -> node 4 -> remaining 13 -> node 11 -> remaining 2.

Leaf 7: 2 == 7 is false. Leaf 2: 2 == 2 is true, so the whole call returns true.

Challenges & Failed Attempts: At first, I checked targetSum == 0 when root == null, which wrongly returned true for an empty tree when targetSum was 0. Moving the check to leaf nodes and returning false for null fixed that edge case.
## 3. Time Complexity
Time Complexity: $O(n)$

In the worst case (no matching path exists, or all nodes must be checked), each node is visited once.

Space Complexity: $O(h)$ for the recursion call stack ($O(n)$ in the worst case for a skewed tree, and $O(\log n)$ for a balanced tree).

## 4. Reflection / Improvement
$O(n)$ is optimal in the worst case, and || short-circuits as soon as a valid path is found. An iterative DFS using a stack of (node, remainingSum) pairs is another straightforward option.