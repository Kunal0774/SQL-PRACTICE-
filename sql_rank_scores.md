# Rank Scores

**Source:** LeetCode Database (Medium) — "Rank Scores"
**Topic:** Window Function (DENSE_RANK)

## Problem
Rank scores from a table without gaps in ranking when there are ties. If two scores are the same, they should have the same rank, and the next rank should not be skipped.

## Table
```
Scores
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| score       | decimal |
+-------------+---------+
```

## My Solution
```sql
SELECT
    score,
    DENSE_RANK() OVER (ORDER BY score DESC) AS 'rank'
FROM Scores
ORDER BY score DESC;
```

## Approach
- `DENSE_RANK()` orders scores descending and assigns the same rank to tied scores, while ensuring the next distinct score gets the very next rank (no gaps).
- No `PARTITION BY` needed here since ranking is global across the whole table, not per group.
- Aliased the output column as `'rank'` since `RANK` is a reserved keyword in SQL.

## Why not RANK() or ROW_NUMBER()
- `ROW_NUMBER()` gives every row a unique number even if scores tie — wrong here since ties must share a rank.
- `RANK()` gives ties the same rank but then **skips** the next rank (e.g., two rows tied at rank 1 → next row gets rank 3). The problem explicitly requires no gaps, so `RANK()` fails this requirement.
- `DENSE_RANK()` is the only function that satisfies both conditions: same rank for ties, no gaps after.

## Key takeaway
- This problem exists specifically to test whether you know the difference between the three ranking functions — a very common interview question in disguise, not just a "write a window function" test.
