# Day 02 — Duplicate Emails

**Source:** LeetCode Database (Easy) — "Duplicate Emails"
**Topic:** GROUP BY / HAVING

## Problem
Write a query to find all duplicate emails in a `Person` table.

## Table
```
Person
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| email       | varchar |
+-------------+---------+
```

## My Solution
```sql
SELECT email
FROM Person
GROUP BY email
HAVING COUNT(email) > 1;
```

## Approach
- `GROUP BY email` collapses all rows into one group per unique email.
- `COUNT(email)` counts how many times each email appears.
- `HAVING COUNT(email) > 1` filters groups (not rows — that's why HAVING, not WHERE) to keep only emails that appear more than once.

## Alternative (self-join) approach
```sql
SELECT DISTINCT p1.email
FROM Person p1
JOIN Person p2
  ON p1.email = p2.email AND p1.id != p2.id;
```
Works but is less efficient on large tables since it's comparing rows pairwise — GROUP BY/HAVING is the cleaner and faster approach here.

## Key takeaway
- `WHERE` filters rows before grouping; `HAVING` filters after aggregation — a common interview gotcha.
- GROUP BY + HAVING is the standard pattern for "find duplicates" type questions.
