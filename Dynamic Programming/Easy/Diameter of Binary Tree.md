**Problem No.:** 543  
**Problem Name:** Diameter of Binary Tree  
**Problem Link:** [LeetCode 543 - Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/description/)


```java
class Solution {
    public int solve(TreeNode root, Result r) {

        if(root == null) return -1;
        int left = solve(root.left,r);
        int right = solve(root.right,r);

        int temp = Math.max(left,right) + 1;
        r.result = Math.max(r.result,left+right+2);
        return temp;
    }
    public int diameterOfBinaryTree(TreeNode root) {
        Result r = new Result();
        r.result = 0;
        solve(root,r);
        return r.result;
    }
}

class Result {
    int result;
}
```
