**Problem No.:** 1844  
**Problem Name:** Replace All Digits with Characters  
**Problem Link:** [LeetCode 1844 - Replace All Digits with Characters](https://leetcode.com/problems/replace-all-digits-with-characters/description/?envType=daily-question&envId=2026-12-13)


```java
class Solution {
    public String replaceDigits(String s) {
        int n = s.length();
        char[] arr = new char[n];
        for(int i=0;i<n;i++) {
            if(i%2 == 0) {
                arr[i] = s.charAt(i);
            }else {
                arr[i] = (char) (97 + ( (s.charAt(i-1) % 97) + (s.charAt(i) - '0') ) % 97);
            }
        }
        return new String(arr); 
    }
}
```
