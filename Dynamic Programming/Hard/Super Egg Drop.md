**Problem No.:** 887  
**Problem Name:** Super Egg Drop  
**Problem Link:** [LeetCode 887 - Super Egg Drop](https://leetcode.com/problems/super-egg-drop/description/)


```java
class Solution {
    static int[][] dp;
    public int solve(int eggs, int floors) {
        if(eggs == 1) return floors;
        if(floors <= 1) return floors;
        if(dp[eggs][floors] != -1) return dp[eggs][floors];
        int min = Integer.MAX_VALUE;
        int l,r,mid;
        l = 1; r = floors;
        while(l<=r) {
            int low,high;
            mid = (l+r)/2;
            if(dp[eggs-1][mid-1] != -1) {
                low = dp[eggs-1][mid-1];
            }else {
                low = solve(eggs-1,mid-1);
                dp[eggs-1][mid-1] = low;
            }
            if(dp[eggs][floors-mid] != -1) {
                high = dp[eggs][floors-mid];
            }else {
                high = solve(eggs,floors-mid);
                dp[eggs][floors-mid] = high;
            }
            int temp = 1 + Math.max(low, high);
            min = Math.min(min,temp);
            if(low >= high) {
                r = mid - 1;
            }else {
                l = mid + 1;
            }
        }
        return dp[eggs][floors] = min;
    }
    public int superEggDrop(int k, int n) {
        dp = new int[101][10001];
        for(int[] row:dp) {
            Arrays.fill(row,-1);
        }
        int result = solve(k,n);
        return result;
    }
}
```
