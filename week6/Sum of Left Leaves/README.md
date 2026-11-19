# Sum of Left Leaves

## 1. Problem
Find the sum of all **left leaves** in a binary tree—nodes that are the left child of their parent and have no children of their own (`left == null && right == null`).

## 2. Approach
At a given node, I inspect root.left. If root.left is non-null and is a leaf (left == null && right == null), I add root.left.val; otherwise I recurse on root.left. I also recurse on root.right to find left leaves inside the right subtree.

Trace: For [3, 9, 20, null, null, 15, 7]:

At root 3, 3.left is 9 (a leaf) -> add 9.

Recurse to 3.right (20): 20.left is 15 (a leaf) -> add 15; 20.right is 7 (a right child, not a left leaf) -> skipped.

Total: 9 + 15 = 24.

Challenges & Failed Attempts: My first thought was just summing any node where node.left == null && node.right == null, which mistakenly included right leaves like 7. Checking whether the left child is a leaf makes the rule accurate.
## 3. Time Complexity
Time Complexity: $O(n)$

Every node in the tree is visited at most once.

Space Complexity: $O(h)$ for the recursion call stack ($O(n)$ in the worst case for a skewed tree, and $O(\log n)$ for a balanced tree).

## 4. Reflection / Improvement
Already optimal in time and space. Passing a boolean isLeft flag into a helper method is another clean way to write it.