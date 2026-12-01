
# LeetCode 121 – Best Time to Buy and Sell Stock

- **University:** Altınbaş University
- **Course:** CE101 – Algorithms and Computer Programming I
- **Instructor:** Dr. Öğr. Üyesi F. Kuzey Edeş Huyal
- **Repository:** https://github.com/hazalyilmaz20/CE101-LeetCode-121-Final

## Problem Description

The goal of this problem is to find the maximum profit that can be achieved by buying a stock on one day and selling it on a later day.

Only one transaction is allowed. If no profitable transaction is possible, the function returns `0`.

## Files

- `original.c`: Original algorithm implementation using nested loops.
- `optimized_time.c`: Optimized algorithm with O(n) time complexity.
- `optimized_space.c`: Optimized algorithm with O(1) auxiliary space complexity.
- `report.docx`: Assignment report in Word format.
- `report.pdf`: Assignment report in PDF format.
- `screenshots/test_original.png`: Original program execution.
- `screenshots/extra_tests.png`: Additional test cases and edge-case testing.
- `screenshots/optimized_time.png`: Time-optimized program execution.
- `screenshots/optimized_space.png`: Space-optimized program execution.
- `AI_Evidence/`: Screenshots of three representative ChatGPT interactions.

## Compile and Run (GCC, C99)

The programs can be compiled and executed using the following commands:

### Original Algorithm

```bash
gcc -std=c99 -Wall -Wextra original.c -o original
./original
```

### Time-Optimized Algorithm

```bash
gcc -std=c99 -Wall -Wextra optimized_time.c -o optimized_time
./optimized_time
```

### Space-Optimized Algorithm

```bash
gcc -std=c99 -Wall -Wextra optimized_space.c -o optimized_space
./optimized_space
```

## Complexity Analysis

| Algorithm | Time Complexity | Auxiliary Space Complexity |
|---|---|---|
| Original | O(n²) | O(n) |
| Optimized Time | O(n) | O(1) |
| Optimized Space | O(n) | O(1) |

The optimized algorithms eliminate the additional array and use a single-pass approach to improve both time and auxiliary space complexity.

## Testing

Four test cases were evaluated using OnlineGDB.

| Test | Input | Expected Output | Actual Output |
|---|---|---|---|
| Test 1 | [7, 1, 5, 3, 6, 4] | 5 | 5 |
| Test 2 | [7, 6, 4, 3, 1] | 0 | 0 |
| Test 3 | [5] | 0 | 0 |
| Test 4 | [2, 1, 3] | 2 | 2 |

All four test cases produced the expected outputs.

The original.c file contains the two starter test cases. Additional tests were performed separately and documented in the screenshots folder. Both optimized implementations include all four test cases.

## AI Usage and Disclosure

ChatGPT was used to support:

- Understanding the original C algorithm.
- Time and space complexity analysis.
- Algorithm optimization and code development.
- Test case preparation and result verification.
- Assignment report preparation.

The AI suggestions were reviewed and evaluated by comparing the program outputs with the expected results.

Three representative AI interactions are documented in the AI_Evidence folder and Appendix A of the assignment report.

## Tools Used

- C Programming Language
- OnlineGDB
- GCC Compiler
- GitHub
- ChatGPT

## Conclusion

The original and optimized algorithms were tested and compared successfully.

The single-pass approach improves time complexity from O(n²) to O(n) and reduces auxiliary space complexity from O(n) to O(1), while preserving correct results for all tested inputs.
