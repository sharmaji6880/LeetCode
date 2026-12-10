**Problem No.:** 2295  
**Problem Name:** Replace Elements in an Array  
**Problem Link:** [LeetCode 2295 - Replace Elements in an Array](https://leetcode.com/problems/replace-elements-in-an-array/description/)


```java
class Solution {
    public int[] arrayChange(int[] nums, int[][] operations) {
        int n = nums.length, m = operations.length;

        Map<Integer,Integer> map = new HashMap<>();

        for(int i=0;i<n;i++) {
            map.put(nums[i],i);
        }
        for(int i=0;i<m;i++) {
            int key = operations[i][0];
            int replacement = operations[i][1];
            int index = map.get(key);

            nums[index] = replacement;
            map.remove(key);
            map.put(replacement,index);
        }
        return nums;
    }
}
```
