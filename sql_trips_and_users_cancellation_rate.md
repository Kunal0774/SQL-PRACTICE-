# Trips and Users — Cancellation Rate

**Source:** LeetCode Database (Medium) — "Trips and Users"
**Topic:** Multi-table JOIN + CASE + Aggregation

## Problem
Find the cancellation rate of requests made by unbanned users, per day, rounded to 2 decimals, for a given date range.

## Tables
```
Trips
+-------------+----------+
| id          | int      |
| client_id   | int      |
| driver_id   | int      |
| status      | enum     |  -- 'completed','cancelled_by_driver','cancelled_by_client'
| request_at  | date     |
+-------------+----------+

Users
+-------------+---------+
| users_id    | int     |
| banned      | enum    |  -- 'Yes' / 'No'
| role        | enum    |  -- 'client' / 'driver'
+-------------+---------+
```

## My Solution
```sql
SELECT
    t.request_at AS Day,
    ROUND(
        SUM(CASE WHEN t.status != 'completed' THEN 1 ELSE 0 END) / COUNT(*),
        2
    ) AS 'Cancellation Rate'
FROM Trips t
JOIN Users uc ON t.client_id = uc.users_id AND uc.banned = 'No'
JOIN Users ud ON t.driver_id = ud.users_id AND ud.banned = 'No'
WHERE t.request_at BETWEEN '2013-10-01' AND '2013-10-03'
GROUP BY t.request_at;
```

## Approach
- Joined `Trips` to `Users` twice — once for the client, once for the driver — filtering both to `banned = 'No'` directly in the JOIN condition so banned-user trips never enter the aggregation at all.
- Used `CASE WHEN status != 'completed'` inside `SUM()` to count cancelled trips per day.
- Divided by `COUNT(*)` (total trips that day) to get the rate, wrapped in `ROUND(..., 2)` for the required precision.
- `GROUP BY t.request_at` produces one row per day.

## Common mistake to avoid
Filtering banned users with a `WHERE` clause after joining both roles in one condition can accidentally exclude valid rows if not written carefully — filtering inside each JOIN (as above) keeps the logic per-role and avoids that bug.

## Key takeaway
- Multi-role joins (client + driver both being "users") are common in marketplace-style schemas (rides, food delivery, lending platforms) — the pattern of joining the same lookup table twice with different aliases is worth having memorized.
