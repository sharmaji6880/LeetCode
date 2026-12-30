**Problem No.:** 124  
**Problem Name:** Binary Tree Maximum Path Sum  
**Problem Link:** [LeetCode 124 - Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/description/)


```java
class Solution {
    public int solve(TreeNode root, Sum s) {
        if(root == null) return 0;
        int left = solve(root.left,s);
        int right = solve(root.right,s);

        int temp = Math.max(left,right) + root.val;
        s.sum = Math.max(s.sum,left + right + root.val);
        return temp > 0 ? temp : 0;
    }
    public int maxPathSum(TreeNode root) {
        Sum s = new Sum();
        s.sum = Integer.MIN_VALUE;
        solve(root,s);
        return s.sum;
    }
}

class Sum {
    int sum;
}
```
