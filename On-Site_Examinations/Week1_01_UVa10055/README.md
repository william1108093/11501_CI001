# Code Review Report: UVa 10055 - Hashmat the Brave Warrior

## 1. Problem Information
- **Platform:** UVa Online Judge
- **Problem ID:** 10055
- **Problem Title:** Hashmat the Brave Warrior
- **Problem Link:** https://onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&page=show_problem&problem=996
- **Language / Version:** C++ (C++17)
- **Submission Result:** Accepted
- **Source Code (Initial/Fail):** `src/UVa10055_fail.cpp`
- **Source Code (Final/Accepted):** `src/UVa10055.cpp`
- **Review Date:** 2026-11-28

## 2. Problem Statement in My Own Words
- **Input:** Multiple lines until End-of-File (EOF). Each line contains two non-negative integers representing the number of soldiers in Hashmat's army and his opponent's army.
- **Expected Output:** For each line of input, output a single non-negative integer representing the absolute difference between the two army sizes, followed by a newline.
- **Main Rules / Constraints:** The input integers are not greater than $2^{32}$. The first number is not guaranteed to be smaller than the second number.
- **Core Task:** Read pairs of large integers until EOF and compute their absolute difference without integer overflow.

## 3. Thinking Logic and Solution Strategy

### Initial Thoughts
- My first idea was to read two integers `a` and `b` using `int` inside a `while (cin >> a >> b)` loop and print `abs(a - b)`.
- The main risk is **integer overflow**: a 32-bit signed `int` only holds values up to $2^{31} - 1 \approx 2.14 \times 10^9$, whereas the problem allows values up to $2^{32} \approx 4.29 \times 10^9$.
- Using `int` causes overflow and produces negative or wrapped-around results on large inputs.

### Final Strategy
- Use 64-bit signed integers (`long long`) to store both inputs and compute the absolute difference with `llabs(a - b)` (or `abs(a - b)` in `<cmath>`/`<cstdlib>`).
- **Why it works:** A 64-bit signed `long long` supports values up to $2^{63} - 1 \approx 9.22 \times 10^{18}$, which easily accommodates $2^{32}$ and avoids any overflow during subtraction.
- **Edge cases considered:** `a > b`, `a < b`, `a == b`, both values equal to `0`, and values reaching $2^{32}$.

### Complexity Analysis
- **Time Complexity:** $O(N)$, where $N$ is the number of test cases (each case takes $O(1)$ time).
- **Space Complexity:** $O(1)$ — Only two `long long` variables are stored in memory.
- **Constraint Satisfaction:** Constant work per line easily passes within the UVa time and memory limits.

## 4. Pseudocode
```text
START
1. WHILE reading two 64-bit integers a and b succeeds (until EOF):
2.     Compute diff = |a - b|.
3.     Print diff followed by a newline.
4. END WHILE
END
