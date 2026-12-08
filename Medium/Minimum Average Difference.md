**Problem No.:** 2256  
**Problem Name:** Minimum Average Difference  
**Problem Link:** [LeetCode 2256 - Minimum Average Difference](https://leetcode.com/problemset/)


```java
class Solution {
    public int minimumAverageDifference(int[] nums) {
        int n = nums.length;
        long[] pSum = new long[n];
        pSum[0] = nums[0];

        for(int i=1;i<n;i++) {
            pSum[i] = pSum[i-1] + nums[i];
        }
        long minAvg = Long.MAX_VALUE, avg;
        int index = -1;

        for(int i=n-1;i>=0;i--) {
            long avg1 = pSum[i] / (i+1);
            long avg2 = i == n-1 ? 0 : ( pSum[n-1] - pSum[i] ) / (n-i-1);
            avg = Math.abs(avg1-avg2);
            if(avg <= minAvg) {
                minAvg = avg;
                index = i;
            }
        }
        return index;
    }
}
```
