# Consecutive Numbers

**Source:** LeetCode Database (Medium) — "Consecutive Numbers"
**Topic:** Window Function (LAG/LEAD)

## Problem
Find all numbers that appear at least 3 times consecutively in a table.

## Table
```
Logs
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| num         | varchar |
+-------------+---------+
```

## My Solution
```sql
SELECT DISTINCT l1.num AS ConsecutiveNums
FROM Logs l1
JOIN Logs l2 ON l1.id = l2.id - 1
JOIN Logs l3 ON l1.id = l3.id - 2
WHERE l1.num = l2.num AND l2.num = l3.num;
```

## Approach
- Self-join the table three times, offsetting `id` by 0, 1, and 2 to line up three consecutive rows side by side.
- Check that all three aligned rows share the same `num` value.
- `DISTINCT` avoids duplicate results if a number repeats 4+ times consecutively (which would otherwise match this pattern more than once).

## Alternative (window function) approach
```sql
SELECT DISTINCT num AS ConsecutiveNums
FROM (
    SELECT
        num,
        LAG(num, 1) OVER (ORDER BY id) AS prev1,
        LAG(num, 2) OVER (ORDER BY id) AS prev2
    FROM Logs
) t
WHERE num = prev1 AND num = prev2;
```
`LAG()` avoids multiple self-joins and scales better as the "consecutive count" requirement grows (e.g., 4 or 5 in a row instead of 3).

## Key takeaway
- Self-joins with an `id` offset are a classic pattern for "consecutive rows" problems, but window functions (`LAG`/`LEAD`) generalize better and are usually the answer interviewers want to see.
