# Day 04 — Rising Temperature

**Source:** LeetCode Database (Easy-Medium) — "Rising Temperature"
**Topic:** Self JOIN + Date Functions

## Problem
Find all dates where the temperature was higher than the temperature on the previous day (previous calendar day, not just previous row).

## Table
```
Weather
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| id            | int     |
| recordDate    | date    |
| temperature   | int     |
+---------------+---------+
```

## My Solution
```sql
SELECT w2.id
FROM Weather w1
JOIN Weather w2
  ON w2.recordDate = DATE_ADD(w1.recordDate, INTERVAL 1 DAY)
WHERE w2.temperature > w1.temperature;
```

## Approach
- Self-join the table to itself: `w1` represents "yesterday," `w2` represents "today."
- The join condition `w2.recordDate = DATE_ADD(w1.recordDate, INTERVAL 1 DAY)` makes sure we're only comparing genuinely consecutive calendar dates — not just consecutive rows (important if there are gaps in dates).
- `WHERE w2.temperature > w1.temperature` filters to only the days where today's temp beat yesterday's.

## Alternative (window function) approach
```sql
SELECT id
FROM (
    SELECT
        id,
        temperature,
        LAG(temperature) OVER (ORDER BY recordDate) AS prev_temp,
        LAG(recordDate) OVER (ORDER BY recordDate) AS prev_date,
        recordDate
    FROM Weather
) t
WHERE temperature > prev_temp
  AND recordDate = DATE_ADD(prev_date, INTERVAL 1 DAY);
```
`LAG()` avoids a self-join entirely, which is more efficient on large tables — still need the date check since `LAG()` just gets the previous *row*, not necessarily the previous *day*.

## Key takeaway
- Never assume "previous row" = "previous day" — always validate with an explicit date condition if there could be gaps in the data. This is a common trap in date-based SQL questions.
