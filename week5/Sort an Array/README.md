
# Sort an Array

## 1. Problem
The task is to sort an array of numbers from smallest to largest.

## 2. Approach
I used Merge Sort. First, I divide the array into two parts. Then I divide the parts again until there is only one number left. After that, I compare the numbers and put them back in the correct order.

Example:

Input: [5, 2, 3, 1]

First, I split it into [5, 2] and [3, 1].

Then I get [5], [2], [3], [1].

After sorting and merging, the result is [1, 2, 3, 5].

At first, it was a little difficult to understand how to merge the arrays. I needed to compare the elements and also remember to copy the remaining elements.

## 3. Time Complexity
Time Complexity: O(n log n)

The array is divided into halves, so there are about log n levels. At each level, all elements are compared and merged. This gives O(n log n).

Space Complexity: O(n)

Extra arrays are created to store the left and right parts.

## 4. Reflection / Improvement
A solution with nested loops could take O(n^2) time. Merge Sort is faster for large arrays. It is possible to improve memory usage by reusing a temporary array.
