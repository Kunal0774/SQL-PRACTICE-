# Day 01 — Second Highest Salary

**Source:** LeetCode Database (Medium) — "Second Highest Salary"
**Topic:** Aggregation, Subquery / OFFSET

## Problem
Write a query to find the second highest distinct salary from an `Employee` table.
If there is no second highest salary, return `null`.

## Table
```
Employee
+-------------+------+
| Column Name | Type |
+-------------+------+
| id          | int  |
| salary      | int  |
+-------------+------+
```

## My Solution
```sql
SELECT
    (SELECT DISTINCT salary
     FROM Employee
     ORDER BY salary DESC
     LIMIT 1 OFFSET 1) AS SecondHighestSalary;
```

## Approach
- Used `DISTINCT` to remove duplicate salary values so ties don't skip a rank.
- `ORDER BY salary DESC` puts the highest salary first.
- `LIMIT 1 OFFSET 1` skips the top row and grabs the next one (the second highest).
- Wrapped in a subquery so if no second value exists, the outer query naturally returns `NULL` instead of erroring.

## Alternative (window function) approach
```sql
SELECT salary AS SecondHighestSalary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM Employee
) ranked
WHERE rnk = 2
LIMIT 1;
```
`DENSE_RANK()` is more extensible if asked for "Nth highest" later — just change `rnk = N`.

## Key takeaway
- `LIMIT/OFFSET` is quick for fixed small-N problems.
- `DENSE_RANK()` scales better and is what I'd use in an interview to show I understand window functions, not just tricks.
