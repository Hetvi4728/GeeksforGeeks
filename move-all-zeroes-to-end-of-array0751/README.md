# [Move All Zeroes to End](https://leetcode.com/problems/move-all-zeroes-to-end-of-array0751/)

- **Difficulty**: DSA

## Solution (cpp)
```cpp
class Solution {
  public:
    void pushZerosToEnd(vector<int>& arr) {
        int j = 0;

        for (int i = 0; i < arr.size(); i++) {
            if (arr[i] != 0) {
                swap(arr[i], arr[j]);
                j++;
            }
        }
    }
};
```
