**Problem No.:** 974  
**Problem Name:** Subarray Sums Divisible by K  
**Problem Link:** [LeetCode 974 - Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/description/)


```java
class Solution {
    public int subarraysDivByK(int[] nums, int k) {
        int count = 0, n = nums.length, sum;
        int[] pSum = new int[n];
        pSum[0] = nums[0];
        for(int i=1;i<n;i++) {
            pSum[i] = pSum[i-1] + nums[i];
        }
        Map<Integer, Integer> map = new HashMap<>();
        map.put(0,1);
        for(int i=0;i<n;i++) {
            int rem =  ((pSum[i] % k) + k ) % k;
            if(map.containsKey(rem)) {
                count += map.get(rem);
            }
            map.put(rem,map.getOrDefault(rem,0) + 1);
        }
        return count;
    }
}
```
