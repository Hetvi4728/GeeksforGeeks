# [2301. Match Substring After Replacement](https://leetcode.com/problems/match-substring-after-replacement/)

- **Difficulty**: Hard
- **Contest Elo Rating**: `1861` (BWC 80 Q3)
- **Companies**: Discord

## Solution (cpp)
```cpp

class Solution {
public:
    bool matchReplacement(string s, string sub, vector<vector<char>>& mappings) {
        bool mp[128][128] = {};

        for (int i = 0; i < 128; i++)
            mp[i][i] = true;

        for (auto &v : mappings)
            mp[v[0]][v[1]] = true;

        for (int i = 0; i + sub.size() <= s.size(); i++) {
            bool ok = true;

            for (int j = 0; j < sub.size(); j++) {
                if (!mp[sub[j]][s[i + j]]) {
                    ok = false;
                    break;
                }
            }

            if (ok) return true;
        }

        return false;
    }
};

```
