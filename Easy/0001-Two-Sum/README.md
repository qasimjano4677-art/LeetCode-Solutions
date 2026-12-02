
# 0001. Two Sum

| Property | Details |
|---|---|
| LeetCode Number | 1 |
| Difficulty | Easy |
| Topics | Array, Hash Table |
| Language | C++ |
| Status | Accepted |
| Algorithm | Brute Force |

**Problem:** [Two Sum — LeetCode](https://leetcode.com/problems/two-sum/)

## 1. Approach: Brute Force

The solution uses two nested loops to examine every possible pair of elements in the array.

- The outer loop selects the first element.
- The inner loop selects the second element, starting from the next index.
- If their sum equals the target, their indices are returned immediately.

This approach ensures that each possible pair is checked without using the same element twice.

## 2. Complexity Analysis

| Complexity | Result | Explanation |
|---|---|---|
| Time | O(n²) | Two nested loops examine possible pairs. |
| Auxiliary Space | O(1) | No additional data structure is used. |

## 3. Submission Performance

| Metric | Result |
|---|---|
| Submission Status | Accepted |
| Test Cases Passed | 66 / 66 |
| Runtime | 43 ms |
| Memory | 14.2 MB |

*Runtime and memory are the values reported by LeetCode at submission time.*

## 4. Key Concepts Learned

- Array traversal
- Nested loops
- Brute Force algorithm
- Time and space complexity
- Returning multiple indices using a vector

## 5. Solution

See [solution.cpp](solution.cpp).
