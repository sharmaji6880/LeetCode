**Problem No.:** 1884  
**Problem Name:** Egg Drop With 2 Eggs and N Floors  
**Problem Link:** [LeetCode 1884 - Egg Drop With 2 Eggs and N Floors](https://leetcode.com/problems/egg-drop-with-2-eggs-and-n-floors/description/)


```java
class Solution {
    static int[][] dp;
    public int solve(int eggs, int floors) {
        if(eggs == 1) return floors;
        if(floors <= 1) return floors;
        if(dp[eggs][floors] != -1) return dp[eggs][floors];
        int min = Integer.MAX_VALUE;
        for(int k=1;k<=floors;k++) {
            int temp = 1 + Math.max(solve(eggs-1,k-1), solve(eggs,floors-k));
            min = Math.min(min,temp);
        }
        return dp[eggs][floors] = min;
    }
    public int twoEggDrop(int n) {
        dp = new int[3][1001];
        int eggs = 2;
        for(int[] row:dp) {
            Arrays.fill(row,-1);
        }
        int result = solve(eggs,n);
        return result;
    }
}
```
