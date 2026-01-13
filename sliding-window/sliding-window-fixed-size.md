# Sliding Window Pattern (Fixed Size) 🪟

## What is Sliding Window?
A **window** is a group of `k` consecutive elements.
Instead of recalculating the sum for every window, we **reuse the previous sum** by sliding the window.
Sliding Window is a technique used to solve subarray or substring problems by maintaining a window and sliding it forward.

Real-life example:
Tracking calories for 3 consecutive days while shifting one day at a time.

## When & Why to Use?
Use this pattern when the problem involves:
- Subarrays or substrings
- Consecutive elements (K)
- Fixed or variable window size
- Do we need to find longest/shortest/count/min/max/avg ?

Why?

It optimizes brute-force solutions from O(n²) to O(n).

## Time & Space Complexity
- Time: O(n)
- Space: O(1)

## Key Variables / Formulas
- wSum → sum of current window size elements
- wMax → maximum result so far

## Window logic at each step:
1. ➕ add new element (right)
2. ➖ remove old element (left) 
  **wSum -= leftmost**
  i.e., **wSum = wSum - arr[i - (k-1)]**
3. 🔄 update wMax = max(wMax, wSum)
  
## Example (Fixed Window)
Array: [2, 1, 5, 1, 3, 2]  
k = 3

Windows (addition of elements of window size):
- 2 + 1 + 5 = 8 (arr[0] to k size), for next sum the element to be removed is 2 i.e., arr[i - (k-1)] and to be added is 1.
- 1 + 5 + 1 = 7 (arr[1] to k size) and so on
- 5 + 1 + 3 = 9 → Max = 9
- 1 + 3 + 2 = 6

## For Practice:
https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1

## Template (Fixed Window)

<img width="1086" height="439" alt="image" src="https://github.com/user-attachments/assets/152e035f-51e8-4789-8f32-b3fb79569ac0" />

