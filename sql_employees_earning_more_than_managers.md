# Employees Earning More Than Their Managers

**Source:** LeetCode Database (Easy-Medium) — "Employees Earning More Than Their Managers"
**Topic:** Self JOIN

## Problem
Find employees who earn more than their direct manager.

## Table
```
Employee
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| name        | varchar |
| salary      | int     |
| managerId   | int     |
+-------------+---------+
```

## My Solution
```sql
SELECT e1.name AS Employee
FROM Employee e1
JOIN Employee e2 ON e1.managerId = e2.id
WHERE e1.salary > e2.salary;
```

## Approach
- Self-join the table: `e1` represents the employee, `e2` represents that employee's manager (found by matching `e1.managerId = e2.id`).
- Filter to rows where the employee's salary exceeds their manager's salary.
- Employees with no manager (`managerId IS NULL`) are automatically excluded since the join has nothing to match on — no extra filtering needed.

## Common mistake to avoid
Forgetting the join direction — joining `e1.id = e2.managerId` would incorrectly compare an employee to their *subordinate*, not their manager. Always double check which side of the self-join represents which role.

## Key takeaway
- Self-joins for hierarchical/reporting relationships (employee-manager, category-subcategory) all follow this same pattern: alias the table twice, and join on the foreign key that links a row to another row in the same table.
