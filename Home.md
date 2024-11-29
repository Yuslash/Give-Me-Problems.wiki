# **Two Sums**

## **Problem Statement**
Given an array of integers `nums` and an integer `target`, return the **indices** of the two numbers such that they add up to the `target`.

---

## **Understanding**
- **Example Input**:

nums = [2, 7, 11, 15] target = 9

- **Explanation**:
- The two numbers that sum up to `target` are `2` and `7`.
- Their indices in the array are `[0, 1]`.
- **Output**: `[0, 1]`.

---

## **Approach**

### 1. **Brute Force (Two Loops)**
We can solve this problem by using two nested loops:
- The outer loop picks each number.
- The inner loop checks all subsequent numbers to find a pair that adds up to the target.

### **Steps**:
1. Traverse the array using the outer loop.
2. Use the inner loop to compare the current number with the rest of the numbers.
3. Check if the sum equals the target.
4. If a match is found, return the indices.
5. If no match is found, return an empty array.

---

## **Code (Two Loops)**
```javascript
var twoSum = function(nums, target) {
for (let i = 0; i < nums.length; i++) {
  for (let j = i + 1; j < nums.length; j++) {
    if (nums[i] + nums[j] === target) {
      return [i, j]
    }
  }
}
return []
}

// Example Usage
var nums = [2, 17, 7, 15]
var target = 9
console.log(twoSum(nums, target)) // Output: [0, 2]
