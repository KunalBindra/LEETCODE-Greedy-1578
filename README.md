# LEETCODE-Greedy-1578
---

### 💡 **Goal of the problem**

We’re given:

* A string `colors` (like `"abaac"`).
* An array `neededTime[]` of the same length.

We must **remove balloons** so that **no two adjacent balloons have the same color**, and we minimize the total time spent removing them.

Each balloon takes `neededTime[i]` seconds to remove.

---

### 🧩 **Code Summary**

```java
class Solution {
    public int minCost(String colors, int[] neededTime) {
        int time = 0;
        int prev = 0;
        for (int i = 0; i < colors.length(); i++) {
            if (i > 0 && colors.charAt(i) != colors.charAt(i - 1)) {
                prev = 0;
            }
            int curr = neededTime[i];
            time += Math.min(curr, prev);
            prev = Math.max(prev, curr);
        }
        return time;
    }
}
```

---

### ⚙️ **Variable meanings**

* `time` → total time spent removing balloons
* `prev` → time of the **previous balloon kept** (the one not removed)
* `curr` → current balloon’s removal time

---

### 🧮 **Example Dry Run**

Let’s take:
`colors = "abaac"`
`neededTime = [1, 2, 3, 4, 5]`

| i | color | curr | condition          | action               | time | prev       |
| - | ----- | ---- | ------------------ | -------------------- | ---- | ---------- |
| 0 | a     | 1    | (i=0 → skip if)    | `time += min(1,0)=0` | 0    | max(0,1)=1 |
| 1 | b     | 2    | `a != b → prev=0`  | `time += min(2,0)=0` | 0    | max(0,2)=2 |
| 2 | a     | 3    | `b != a → prev=0`  | `time += min(3,0)=0` | 0    | max(0,3)=3 |
| 3 | a     | 4    | `a == a → skip if` | `time += min(4,3)=3` | 3    | max(3,4)=4 |
| 4 | c     | 5    | `a != c → prev=0`  | `time += min(5,0)=0` | 3    | max(0,5)=5 |

✅ **Final `time = 3`**

---

### 🧠 **Explanation**

* Between the **two 'a's** at index 2 and 3 (`3` and `4` seconds),
  → We remove the smaller one (`3`)
  → Keep the higher one (`4`)

All other adjacent colors are different → no removal needed.

---

### 🏁 **Final Output**

```
return 3;
```

---

### 🔍 **In short:**

This algorithm:

1. Traverses each balloon.
2. If consecutive balloons have the same color, it **adds the smaller removal time** to `time` and keeps the one with higher removal time (`prev`).
3. If colors differ, it resets `prev` to `0` since a new color segment starts.

---
