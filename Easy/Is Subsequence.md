**Problem No.:** 392  
**Problem Name:** Is Subsequence  
**Problem Link:** [LeetCode 392 - Is Subsequence](https://leetcode.com/problems/is-subsequence/description/)

<!--### Brute Force Method-->

```java
class Solution {
    public boolean isSubsequence(String s, String t) {
        int i=0, j=0;
        int m = s.length(), n = t.length();

        while(i<m && j<n) {
            if(s.charAt(i) == t.charAt(j)) {
                i++;j++;
            }else {
                j++;
            }
        }
        return i == m;
    }
}
```
