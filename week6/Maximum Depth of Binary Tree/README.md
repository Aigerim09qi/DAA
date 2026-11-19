# Maximum Depth of Binary Tree

## 1. Problem
Find the maximum number of nodes along a path from the root node down to the farthest leaf node.

## 2. Approach
An empty node (null) has depth 0. For any non-null node, I compute the maximum depth of its left and right subtrees and add 1 for the current node.

Trace: For [3, 9, 20, null, null, 15, 7]:

maxDepth(9) returns 1.

maxDepth(15) = 1, maxDepth(7) = 1 -> maxDepth(20) = 1 + max(1, 1) = 2.

At root 3: 1 + max(1, 2) = 3.

Challenges & Failed Attempts: Initially I tried passing a depth counter down through parameters and updating an external variable, which felt messy. Returning the height bottom-up turned out much cleaner. Early on, I also forgot + 1 when combining child results.
## 3. Time Complexity
Time Complexity: $O(n)$

Every node in the tree is visited once because we need to check all branches to be certain we found the longest one.

Space Complexity: $O(h)$ for the recursion call stack ($O(n)$ in the worst case for a skewed tree, and $O(\log n)$ for a balanced tree).

## 4. Reflection / Improvement
- $O(h)$ time is already optimal since we cannot skip nodes without risking missing the deepest branch. A breadth-first search (level-order traversal with a queue) is a good alternative if I want to avoid recursion depth limits.