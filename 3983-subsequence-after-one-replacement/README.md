# [3983. Subsequence After One Replacement](https://leetcode.com/problems/subsequence-after-one-replacement/)

- **Difficulty**: Medium
- **Contest Elo Rating**: `1755` (WC 509 Q2)

## Solution (cpp)
```cpp

class Solution {
public:
    bool canMakeSubsequence(string s, string t) {
        int n = s.size();

        if (n > t.size())
            return false;

        int i = 0, j = 0;

        for (char c : t) {
            j = max(j + (s[j] == c), i + 1);

            if (s[i] == c)
                i++;

            if (j == n)
                return true;
        }

        return false;
    }
};

```
