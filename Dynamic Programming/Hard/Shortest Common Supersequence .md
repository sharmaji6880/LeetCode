**Problem No.:** 1092  
**Problem Name:** Shortest Common Supersequence   
**Problem Link:** [LeetCode 1092 - Shortest Common Supersequence ](https://leetcode.com/problems/shortest-common-supersequence/description/)


```java
class Solution {
    public String shortestCommonSupersequence(String str1, String str2) {

        int m = str1.length(), n = str2.length();

        int[][] dp = new int[m+1][n+1];

        for(int i=1;i<m+1;i++) {
            for(int j=1;j<n+1;j++) {
                if(str1.charAt(i-1) == str2.charAt(j-1)) {
                    dp[i][j] = 1 + dp[i-1][j-1];
                }else {
                    dp[i][j] = Math.max(dp[i-1][j],dp[i][j-1]);
                }
            }
        }
      
        String lcs = "", scs = "";
        int i = m, j = n;
        while(i>0 && j>0) {
            if(str1.charAt(i-1) == str2.charAt(j-1)) {
                lcs += str1.charAt(i-1);
                i--;j--;
            }else if(dp[i][j-1] > dp[i-1][j]) {
                j--;
            }else {
                i--;
            }
        }
        
        i = 0; j = 0;
        int k = lcs.length()-1;
        while(i<m && j<n && k>=0) {
            if(str1.charAt(i) == lcs.charAt(k) && str2.charAt(j) == lcs.charAt(k)) {
                scs += str1.charAt(i);
                i++;j++;k--;
            }else if(str1.charAt(i) == lcs.charAt(k)) {
                scs += str2.charAt(j);
                j++;
            }else if(str2.charAt(j) == lcs.charAt(k)) {
                scs += str1.charAt(i);
                i++;
            }else {
                scs += str1.charAt(i);
                scs += str2.charAt(j);
                i++;j++;
            }
        }
        while(i<m) {
            scs += str1.charAt(i);
            i++;
        }
        while(j<n) {
            scs += str2.charAt(j);
            j++;
        }
        return scs;
    }
}
```
