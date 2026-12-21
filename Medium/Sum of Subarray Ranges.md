**Problem No.:** 2104  
**Problem Name:** Sum of Subarray Ranges  
**Problem Link:** [LeetCode 2104 - Sum of Subarray Ranges](https://leetcode.com/problems/sum-of-subarray-ranges/description/)


```java
class Solution {
    public long subArrayRanges(int[] nums) {
        int n = nums.length;
        long result = 0;

        for(int i=0;i<n;i++) {
            int maxNum = Integer.MIN_VALUE, minNum = Integer.MAX_VALUE;
            for(int j=i;j<n;j++) {
                if(nums[j] > maxNum) {
                    maxNum = nums[j];
                }
                if(nums[j] < minNum) {
                    minNum = nums[j];
                }
                result += maxNum - minNum;
            }
        }
        return result;
    }
}
```
