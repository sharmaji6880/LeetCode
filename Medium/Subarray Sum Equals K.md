> **Problem Number:** 560 <br>
> **Problem Name:** Subarray Sum Equals K <br>
> **Link:** [https://leetcode.com/problems/subarray-sum-equals-k/](https://leetcode.com/problems/subarray-sum-equals-k/) <br>

**C++**

```cpp

    class Solution {
    public:
        int subarraySum(vector<int>& nums, int k) {
            int pSum = 0;
            int count = 0;
            map<int,int> m;
            m[pSum]=1;
            for(int i=0;i<nums.size();i++) {
                pSum+=nums[i];
                if(m.count(pSum-k)) {
                    count+=m[pSum-k];
                }
                m[pSum]++;
            }
            return count;
        }
    };
```
**Java**
```java
class Solution {
    public int subarraySum(int[] nums, int k) {

        int n = nums.length, count = 0;
        int[] pSum = new int[n];
        pSum[0] = nums[0];

        for(int i=1;i<n;i++) {
            pSum[i] = pSum[i-1] + nums[i];
        }
        Map<Integer,Integer> map = new HashMap<>();
        map.put(0,1);
        for(int i=0;i<n;i++) {
            int key = pSum[i] - k;
            if(map.containsKey(key)) {
                count += map.get(key);
            }
            map.put(pSum[i],map.getOrDefault(pSum[i],0) + 1);
        }
        return count;
        
    }
}
```


