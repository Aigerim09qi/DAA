
# Sort List

## 1. Problem
The task is to sort a linked list from smallest to largest.

## 2. Approach
I used Merge Sort again, but this time for a linked list. First, I find the middle of the list using slow and fast pointers. Then I split the list into two parts and sort them separately.

After that, I merge both parts by comparing their values.

Example:

Input: 4 -> 2 -> 1 -> 3

First, I split it into 4 -> 2 and 1 -> 3.

After sorting, I get 2 -> 4 and 1 -> 3.

The final result is 1 -> 2 -> 3 -> 4.

One difficult part was splitting the list correctly. I set slow.next to null to separate the two parts.

## 3. Time Complexity
Time Complexity: O(n log n)

The list is divided into halves. At each level, the algorithm processes all nodes to find the middle and merge the parts. There are about log n levels, so the total time is O(n log n).

Space Complexity: O(log n)

The algorithm uses recursive calls, and the depth of recursion is about log n.

## 4. Reflection / Improvement
Another way is to copy the values into an array and sort them, but this uses extra memory. An iterative Merge Sort could avoid recursive calls and reduce extra space to O(1).
