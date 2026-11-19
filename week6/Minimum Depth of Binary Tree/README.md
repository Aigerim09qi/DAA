# Minimum Depth of Binary Tree

## 1. Problem
Find the minimum number of nodes along a path from the root node down to the nearest **leaf** node (a node with no left and no right child).

## 2. Approach
If a node is null, depth is 0. If one child is null, I cannot take that branch toward a leaf, so I only recurse into the non-null child and add 1. If both children exist, I take 1 + Math.min(minDepth(left), minDepth(right)).

Trace: For [2, null, 3, null, 4, null, 5]:

At root 2, root.left == null, so I go to minDepth(3), then minDepth(4), then minDepth(5) = 1.

Unwinding back up gives 4.

Challenges & Failed Attempts: My first attempt simply did 1 + Math.min(minDepth(root.left), minDepth(root.right)) with 0 for null. On [2, null, 3, null, 4], that gave 1 because left was null, even though 2 is not a leaf. Handling single-child null cases explicitly fixed it.
## 3. Time Complexity
Time Complexity: $O(n)$

In the worst case—such as a skewed chain where the only leaf is at the bottom—we visit all $n$ nodes.

Space Complexity: $O(h)$ for the recursion call stack ($O(n)$ in the worst case for a skewed tree, and $O(\log n)$ for a balanced tree).

## 4. Reflection / Improvement
A level-order BFS using a queue can stop immediately at the first node that has no children, which often finds the answer faster on average and avoids deep recursion.