Welcome to the Give-Me-Problems wiki!

# **Two Sums**
##  Two Arguments in function nums and target both are integers - Indices of the two numbers such they Add up to target

## **My Understanding so far**

*If the target number is 10 then In the Question it says _**Return of the two numbers**_ which means return number such that _**they added upto target**_

*Nums = [2,7,11,17]
*target = 9
*Those two indices that will get the target number - 2 + 7 = 9 
*So in the array the two indices are [0, 1]

#**How? Require Methods**
1. Two Loops - Outer Loop and Inner Loop 
2. One Condition - if i + j === target 
3. Return - the above condition pass then return

#**Syntax**
`var twoSum = function(nums, target) {
  for (let i = 0; i < nums.length; i++) {
    for (let j = i + 1; j < nums.length; j++) {
      if (nums[i] + nums[j] === target) {
        return [i, j]
      }
    }
  }
  return []
}

var nums = [2, 17, 7, 15]

var target = 9

console.log(twoSum(nums, target))`

#**Explaination**
*OuterLoop : Goes through the array, Picking each Numbers
*InnerLoop: Check The Next Number to find a pair that adds up to target
*Condition: if (nums[i]+nums[j] === target) return [i, j]
*It will return [0,1]
