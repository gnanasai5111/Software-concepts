# PostgreSQL – Complete Learning Notes

**Database:** PostgreSQL 18.3  
**Practice Database:** `task_management`  
**Learning Focus:** Backend Development with Python, FastAPI and SQLAlchemy

---

# 1. SQL Fundamentals

## 1.1 SELECT

Used to retrieve data from a table.

```sql
SELECT * FROM users;

SELECT name, email
FROM users;
```

- `SELECT *` retrieves all columns.
- Specify column names when you only need particular fields.

## 1.2 WHERE

Filters rows based on conditions.

```sql
SELECT *
FROM tasks
WHERE status = 'DONE';
```

### Comparison operators

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `!=` or `<>` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

### Logical operators

```sql
SELECT *
FROM tasks
WHERE status = 'DONE'
AND priority = 'HIGH';
```

- `AND`: Both conditions must be true.
- `OR`: At least one condition must be true.
- `NOT`: Reverses a condition.

## 1.3 IN

Checks whether a value matches any value in a list.

```sql
SELECT *
FROM tasks
WHERE status IN ('TODO', 'DONE');
```

Equivalent to:

```sql
WHERE status = 'TODO'
OR status = 'DONE';
```

## 1.4 BETWEEN

Checks whether a value falls within a range. Both boundaries are inclusive.

```sql
SELECT *
FROM tasks
WHERE id BETWEEN 1 AND 10;
```

## 1.5 LIKE and ILIKE

Used for pattern matching.

```sql
SELECT *
FROM users
WHERE name LIKE 'G%';
```

| Pattern | Meaning |
|---|---|
| `'G%'` | Starts with G |
| `'%a'` | Ends with a |
| `'%an%'` | Contains an |
| `'_a%'` | Second character is a |

`LIKE` is case-sensitive in PostgreSQL.

`ILIKE` is case-insensitive.

```sql
SELECT *
FROM users
WHERE name ILIKE '%gnana%';
```

## 1.6 ORDER BY

Sorts query results.

```sql
SELECT *
FROM tasks
ORDER BY created_at DESC;
```

- `ASC`: Ascending (default).
- `DESC`: Descending.

Multiple sorting conditions:

```sql
SELECT *
FROM tasks
ORDER BY priority ASC, created_at DESC;
```

## 1.7 LIMIT and OFFSET

Used for pagination.

```sql
SELECT *
FROM tasks
ORDER BY id
LIMIT 10 OFFSET 10;
```

- `LIMIT`: Number of rows to retrieve.
- `OFFSET`: Number of rows to skip.

Example: Page 2 with 10 records per page.

```sql
LIMIT 10 OFFSET 10;
```

Offset pagination can become expensive for large offsets. Cursor/keyset pagination is an alternative for larger applications.

## 1.8 NULL

NULL represents a missing or unknown value.

Incorrect:

```sql
WHERE deleted_at = NULL;
```

Correct:

```sql
WHERE deleted_at IS NULL;
```

To find non-NULL values:

```sql
WHERE deleted_at IS NOT NULL;
```

Important: NULL is not equal to another NULL using ordinary equality comparison.

## 1.9 Aliases

Give temporary names to columns or tables.

```sql
SELECT
    name AS user_name,
    email AS user_email
FROM users;
```

Table aliases:

```sql
SELECT t.title, p.name
FROM tasks t
JOIN projects p
    ON t.project_id = p.id;
```

## 1.10 CASE

Conditional logic inside SQL queries.

```sql
SELECT
    title,
    priority,
    CASE
        WHEN priority = 'HIGH' THEN 'Urgent'
        WHEN priority = 'MEDIUM' THEN 'Normal'
        ELSE 'Low'
    END AS priority_label
FROM tasks;
```

CASE returns a value based on the first matching condition.

---

# 2. SQL Joins

Joins combine data from multiple tables using related columns.

Our project-management database contains relationships between users, projects and tasks.

## 2.1 INNER JOIN

Returns only matching rows from both tables.

```sql
SELECT
    t.title,
    p.name AS project_name
FROM tasks t
INNER JOIN projects p
    ON t.project_id = p.id;
```

Only tasks with matching projects are returned.

## 2.2 LEFT JOIN

Returns every row from the left table and matching rows from the right table.

```sql
SELECT
    p.name,
    t.title
FROM projects p
LEFT JOIN tasks t
    ON p.id = t.project_id;
```

Projects without tasks are also returned.

For unmatched right-side rows, columns from the right table contain NULL.

Important:

```sql
COUNT(*) 
```

counts the NULL-extended row from a LEFT JOIN.

```sql
COUNT(t.id)
```

counts only matching tasks because `t.id` is NULL when there is no matching task.

## 2.3 RIGHT JOIN

Returns every row from the right table and matching rows from the left table.

```sql
SELECT
    t.title,
    p.name
FROM tasks t
RIGHT JOIN projects p
    ON t.project_id = p.id;
```

Usually, we can rewrite RIGHT JOIN as LEFT JOIN by changing table order.

## 2.4 FULL OUTER JOIN

Returns matching rows and unmatched rows from both tables.

```sql
SELECT *
FROM projects p
FULL OUTER JOIN tasks t
    ON p.id = t.project_id;
```

## 2.5 CROSS JOIN

Returns every possible combination of rows.

```sql
SELECT *
FROM users
CROSS JOIN projects;
```

If users has 5 rows and projects has 4 rows, the result has 20 combinations.

## 2.6 SELF JOIN

A table joins with itself.

Example: Find users who share the same name.

```sql
SELECT
    u1.id,
    u1.name,
    u2.id
FROM users u1
JOIN users u2
    ON u1.name = u2.name
    AND u1.id < u2.id;
```

## 2.7 Many-to-Many Relationships

A many-to-many relationship requires a junction table.

Example:

- One project can have multiple users.
- One user can belong to multiple projects.

Our junction table:

`project_members`

```sql
SELECT
    u.name,
    p.name AS project_name,
    pm.role
FROM project_members pm
JOIN users u
    ON pm.user_id = u.id
JOIN projects p
    ON pm.project_id = p.id;
```

Another many-to-many relationship:

- One task can have multiple assignees.
- One user can be assigned multiple tasks.

Junction table: `task_assignees`.

## 2.8 Important JOIN problem: Row multiplication

Suppose a project has:

- 3 tasks.
- 2 members.

Joining both one-to-many relationships directly can produce 6 rows.

This can cause incorrect aggregation.

For example:

```sql
SELECT
    p.id,
    COUNT(t.id),
    COUNT(pm.user_id)
FROM projects p
LEFT JOIN tasks t
    ON p.id = t.project_id
LEFT JOIN project_members pm
    ON p.id = pm.project_id
GROUP BY p.id;
```

The counts can be inflated.

Possible solutions:

1. `COUNT(DISTINCT t.id)`.
2. Pre-aggregate each relationship separately using CTEs or subqueries.

---

# 3. Aggregate Functions

Aggregate functions calculate a single result from multiple rows.

| Function | Purpose |
|---|---|
| COUNT | Counts rows or non-NULL values |
| SUM | Calculates total |
| AVG | Calculates average |
| MIN | Finds minimum |
| MAX | Finds maximum |

Examples:

```sql
SELECT COUNT(*) FROM tasks;

SELECT AVG(id) FROM tasks;

SELECT MIN(id), MAX(id)
FROM tasks;
```

## 3.1 GROUP BY

Groups rows based on one or more columns.

Example: Count tasks in each project.

```sql
SELECT
    project_id,
    COUNT(*) AS total_tasks
FROM tasks
GROUP BY project_id;
```

Every selected non-aggregated column must be grouped appropriately.

## 3.2 HAVING

Filters groups after aggregation.

```sql
SELECT
    project_id,
    COUNT(*) AS total_tasks
FROM tasks
GROUP BY project_id
HAVING COUNT(*) > 5;
```

### WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| Filters individual rows | Filters groups |
| Before GROUP BY | After GROUP BY |
| Cannot directly filter aggregate results | Can filter aggregate results |

## 3.3 FILTER

Allows conditional aggregation.

```sql
SELECT
    project_id,
    COUNT(*) AS total_tasks,
    COUNT(*) FILTER (
        WHERE status = 'DONE'
    ) AS completed_tasks,
    COUNT(*) FILTER (
        WHERE status = 'TODO'
    ) AS todo_tasks
FROM tasks
GROUP BY project_id;
```

Useful when calculating multiple conditional counts in one query.

## 3.4 Conditional aggregation using CASE

Alternative to FILTER:

```sql
SELECT
    project_id,
    COUNT(*) AS total_tasks,
    COUNT(
        CASE WHEN status = 'DONE' THEN 1 END
    ) AS completed_tasks
FROM tasks
GROUP BY project_id;
```

## 3.5 STRING_AGG

Combines values from multiple rows into one string.

```sql
SELECT
    project_id,
    STRING_AGG(title, ', ') AS task_titles
FROM tasks
GROUP BY project_id;
```

---

# 4. Subqueries and CTEs

## 4.1 Subqueries

A query inside another query.

Example: Find tasks belonging to projects with active status.

```sql
SELECT *
FROM tasks
WHERE project_id IN (
    SELECT id
    FROM projects
    WHERE status = 'active'
);
```

## 4.2 Correlated Subqueries

A subquery that references the outer query.

Example: Find projects that have at least one task.

```sql
SELECT *
FROM projects p
WHERE EXISTS (
    SELECT 1
    FROM tasks t
    WHERE t.project_id = p.id
);
```

The inner query depends on the current outer project row.

## 4.3 EXISTS

Checks whether a subquery returns at least one row.

```sql
SELECT *
FROM projects p
WHERE EXISTS (
    SELECT 1
    FROM tasks t
    WHERE t.project_id = p.id
);
```

## 4.4 NOT EXISTS

Finds rows without matching records.

```sql
SELECT *
FROM projects p
WHERE NOT EXISTS (
    SELECT 1
    FROM tasks t
    WHERE t.project_id = p.id
);
```

Returns projects with no tasks.

`NOT EXISTS` is often safer than `NOT IN` when NULL values might be present.

## 4.5 ANY and ALL

`ANY`: Condition must match at least one returned value.

```sql
SELECT *
FROM tasks
WHERE id > ANY (
    SELECT id
    FROM tasks
    WHERE status = 'DONE'
);
```

`ALL`: Condition must match every returned value.

```sql
SELECT *
FROM tasks
WHERE id > ALL (
    SELECT id
    FROM tasks
    WHERE status = 'DONE'
);
```

## 4.6 CTE – Common Table Expression

A temporary named result set used inside a query.

```sql
WITH project_counts AS (
    SELECT
        project_id,
        COUNT(*) AS total_tasks
    FROM tasks
    GROUP BY project_id
)
SELECT *
FROM project_counts
WHERE total_tasks > 5;
```

CTEs improve readability and help break complex queries into logical steps.

## 4.7 Relational Division

A technique used when we want to find records satisfying ALL conditions in another set.

Example: Find users assigned to every task in a project.

A common approach uses double NOT EXISTS.

```sql
SELECT u.id, u.name
FROM users u
WHERE NOT EXISTS (
    SELECT 1
    FROM tasks t
    WHERE t.project_id = 1
    AND NOT EXISTS (
        SELECT 1
        FROM task_assignees ta
        WHERE ta.task_id = t.id
        AND ta.user_id = u.id
    )
);
```

Logic:

- Find tasks in the project.
- Check whether a user is missing from any task.
- Return users for whom no such missing task exists.

---

# 5. Window Functions

Window functions perform calculations across related rows without collapsing them into one row like GROUP BY.

## 5.1 OVER()

Defines the window over which a function operates.

```sql
SELECT
    id,
    project_id,
    COUNT(*) OVER () AS total_tasks
FROM tasks;
```

Every row contains the total task count.

## 5.2 PARTITION BY

Divides rows into groups for window calculations.

```sql
SELECT
    id,
    project_id,
    COUNT(*) OVER (
        PARTITION BY project_id
    ) AS project_task_count
FROM tasks;
```

Each project gets its own count.

## 5.3 ROW_NUMBER

Assigns a unique sequential number to each row within a window.

```sql
SELECT
    id,
    project_id,
    ROW_NUMBER() OVER (
        PARTITION BY project_id
        ORDER BY created_at DESC
    ) AS row_num
FROM tasks;
```

## 5.4 RANK and DENSE_RANK

Both rank rows, but handle ties differently.

| Function | Example result |
|---|---|
| ROW_NUMBER | 1, 2, 3, 4 |
| RANK | 1, 2, 2, 4 |
| DENSE_RANK | 1, 2, 2, 3 |

Example:

```sql
SELECT
    id,
    priority,
    RANK() OVER (
        ORDER BY priority
    )
FROM tasks;
```

## 5.5 LAG and LEAD

Access previous or next rows.

```sql
SELECT
    id,
    created_at,
    LAG(created_at) OVER (
        ORDER BY created_at
    ) AS previous_task_time
FROM tasks;
```

`LAG`: Previous row.

`LEAD`: Next row.

## 5.6 FIRST_VALUE and LAST_VALUE

Return the first or last value within a window frame.

Important: LAST_VALUE can be surprising because the default frame may end at the current row's peer group.

To get the actual last value in a partition:

```sql
SELECT
    id,
    project_id,
    LAST_VALUE(title) OVER (
        PARTITION BY project_id
        ORDER BY created_at
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND UNBOUNDED FOLLOWING
    )
FROM tasks;
```

## 5.7 NTILE

Divides rows into a specified number of buckets.

```sql
SELECT
    id,
    NTILE(4) OVER (
        ORDER BY created_at
    ) AS bucket
FROM tasks;
```

Divides rows into four groups as evenly as possible.

## 5.8 Running Total

```sql
SELECT
    id,
    created_at,
    COUNT(*) OVER (
        ORDER BY created_at
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS running_count
FROM tasks;
```

## 5.9 Moving Average

```sql
SELECT
    id,
    AVG(id) OVER (
        ORDER BY id
        ROWS BETWEEN 2 PRECEDING
        AND CURRENT ROW
    ) AS moving_average
FROM tasks;
```

## 5.10 ROWS vs RANGE vs GROUPS

These define how window frames are calculated.

- `ROWS`: Physical row positions.
- `RANGE`: Based on ordering values and their peer groups.
- `GROUPS`: Based on peer groups.

## 5.11 PERCENT_RANK and CUME_DIST

- `PERCENT_RANK`: Relative rank of a row.
- `CUME_DIST`: Cumulative distribution of rows up to the current peer group.

## 5.12 PERCENTILE_CONT and PERCENTILE_DISC

Used to calculate percentiles.

- `PERCENTILE_CONT`: Continuous percentile; can interpolate.
- `PERCENTILE_DISC`: Returns an actual value from the dataset.

## 5.13 Named Windows

Avoid repeating the same window definition.

```sql
SELECT
    id,
    project_id,
    ROW_NUMBER() OVER project_window,
    COUNT(*) OVER project_window
FROM tasks
WINDOW project_window AS (
    PARTITION BY project_id
    ORDER BY created_at
);
```

---

# 6. Indexes and Query Optimization

## 6.1 What is an Index?

An index is a database structure that helps PostgreSQL locate rows faster without scanning the entire table in every case.

Think of an index like the index at the back of a textbook.

Instead of reading every page, you can find the relevant page directly.

Example:

```sql
CREATE INDEX idx_tasks_project_id
ON tasks(project_id);
```

Now queries filtering by project ID may benefit from the index.

```sql
SELECT *
FROM tasks
WHERE project_id = 1;
```

Important: An index is not guaranteed to be used. PostgreSQL's planner chooses the execution strategy.

## 6.2 B-tree Index

The default PostgreSQL index type.

Useful for:

- Equality (`=`)
- Range comparisons (`>`, `<`, `BETWEEN`)
- Sorting
- Many common lookup operations

```sql
CREATE INDEX idx_tasks_status
ON tasks(status);
```

## 6.3 Primary Key Index

PostgreSQL automatically creates a unique B-tree index for a primary key.

Example:

```sql
id INTEGER PRIMARY KEY
```

No need to create another index on the same primary key.

## 6.4 Foreign Key Index

PostgreSQL does NOT automatically create an index on the referencing side of a foreign key.

Example:

```sql
project_id INTEGER REFERENCES projects(id)
```

If we frequently search tasks by project ID, create an index:

```sql
CREATE INDEX idx_tasks_project_id
ON tasks(project_id);
```

## 6.5 Unique Index

Ensures that indexed values are unique.

```sql
CREATE UNIQUE INDEX idx_users_email
ON users(email);
```

A UNIQUE constraint also creates a unique index automatically.

## 6.6 Composite Index

An index on multiple columns.

```sql
CREATE INDEX idx_tasks_project_status
ON tasks(project_id, status);
```

Useful for queries filtering by both columns.

The order of columns matters.

This index is generally most useful for:

- `project_id`
- `project_id` and `status`

It is not generally as useful for filtering only by `status`.

## 6.7 EXPLAIN

Shows the query execution plan.

```sql
EXPLAIN
SELECT *
FROM tasks
WHERE project_id = 1;
```

## 6.8 EXPLAIN ANALYZE

Actually executes the query and shows real execution statistics.

```sql
EXPLAIN ANALYZE
SELECT *
FROM tasks
WHERE project_id = 1;
```

Common plan operations:

| Operation | Meaning |
|---|---|
| Seq Scan | Scans table rows |
| Index Scan | Uses index to retrieve rows |
| Bitmap Index Scan | Finds matching tuple locations using an index |
| Bitmap Heap Scan | Fetches matching table rows using the bitmap |

A bitmap scan is a query execution strategy, not a separate index type.

## 6.9 Why PostgreSQL may choose Seq Scan

Even if an index exists, PostgreSQL may choose a sequential scan.

Reasons:

- Table is small.
- Query returns a large percentage of rows.
- Sequential scanning is cheaper.
- Index lookup and heap access would cost more.

## 6.10 ANALYZE

Collects table statistics for the query planner.

```sql
ANALYZE tasks;
```

## 6.11 Index Trade-offs

Indexes improve many read queries but have costs:

- Consume disk space.
- Slow down INSERT operations.
- Add overhead to UPDATE and DELETE.
- Require maintenance.

Create indexes based on actual query patterns, not on every column.

---

# 7. Database Design and Normalization

Normalization organizes data to reduce unnecessary redundancy and prevent update anomalies.

## 7.1 First Normal Form – 1NF

Rules:

- Each column contains atomic values.
- No repeating groups.
- Each row can be uniquely identified.

Bad example:

| user_id | skills |
|---|---|
| 1 | Python, SQL, React |

Better:

`users`

| id | name |
|---|---|
| 1 | Gnana |

`user_skills`

| user_id | skill |
|---|---|
| 1 | Python |
| 1 | SQL |
| 1 | React |

Atomic means one value treated as a single unit for the application's data model, not necessarily one word.

## 7.2 Second Normal Form – 2NF

Must satisfy 1NF.

Every non-key attribute must depend on the whole candidate key, not just part of a composite candidate key.

Example:

`student_id + course_id → marks`

But:

`student_id → student_name`

Student name depends only on part of the composite key.

Move student information into a separate Students table.

## 7.3 Third Normal Form – 3NF

Must satisfy 2NF.

Non-key attributes should not depend transitively on a candidate key.

Example:

`employee_id → department_id`

`department_id → department_name`

Department name depends on department ID, not directly on employee ID.

Move department details into a separate Departments table.

## 7.4 BCNF

A stronger form of 3NF.

For every non-trivial functional dependency, the determinant must be a superkey.

## 7.5 Candidate Key

A minimal set of columns that uniquely identifies a row.

Example:

If both `id` and `email` are unique, both may be candidate keys.

- Primary key: Selected candidate key.
- Alternate key: Other candidate key.
- Superkey: Any set of columns that uniquely identifies a row, possibly with unnecessary extra columns.
- Composite key: Key made from multiple columns.

## 7.6 Natural vs Surrogate Keys

Natural key:

A real-world value with business meaning, such as email.

Surrogate key:

An artificial/generated identifier, such as an identity column.

## 7.7 Relationships

| Relationship | Meaning |
|---|---|
| One-to-One | One row relates to one row |
| One-to-Many | One row relates to multiple rows |
| Many-to-Many | Multiple rows relate to multiple rows |

Many-to-many relationships require junction tables.

## 7.8 Referential Integrity

Foreign keys maintain valid relationships between tables.

Common actions:

| Action | Meaning |
|---|---|
| CASCADE | Propagate deletion/update |
| RESTRICT | Prevent operation when references exist |
| SET NULL | Set referencing FK to NULL |
| NO ACTION | Check constraint at its configured check time |

`SET NULL` requires a nullable foreign-key column.

Example:

```sql
project_id INTEGER REFERENCES projects(id)
ON DELETE CASCADE
```

In our project-management application, we use soft deletion (`deleted_at`) in important tables.

Remember: Soft deletion does not trigger `ON DELETE CASCADE`, because the row is not physically deleted. The application must handle related soft deletes itself.

## 7.9 Denormalization

Intentionally duplicates data to improve read performance or simplify certain queries.

Use only when justified by measured performance or application requirements.

---

# 8. Transactions and ACID

## 8.1 What is a Transaction?

A transaction groups multiple database operations into one logical unit of work.

```sql
BEGIN;

UPDATE demo_accounts
SET balance = balance - 500
WHERE id = 1;

UPDATE demo_accounts
SET balance = balance + 500
WHERE id = 2;

COMMIT;
```

Both operations succeed together.

If something goes wrong:

```sql
ROLLBACK;
```

## 8.2 ACID Properties

| Property | Meaning |
|---|---|
| Atomicity | All operations succeed or none do |
| Consistency | Constraints and database rules remain valid |
| Isolation | Concurrent transactions are controlled |
| Durability | Committed changes persist |

## 8.3 Implicit and Explicit Transactions

PostgreSQL runs individual statements in transactions automatically when no explicit transaction is open.

For multiple operations that must succeed together, use:

```sql
BEGIN;
-- operations
COMMIT;
```

## 8.4 Isolation Levels

| Isolation Level | Behaviour |
|---|---|
| READ UNCOMMITTED | PostgreSQL treats it as READ COMMITTED |
| READ COMMITTED | Default PostgreSQL isolation |
| REPEATABLE READ | Stable transaction snapshot |
| SERIALIZABLE | Transactions behave as if executed serially |

### READ COMMITTED

Each statement gets a fresh snapshot.

A transaction may see updated committed data in a later query.

### REPEATABLE READ

Queries use the same transaction snapshot.

In PostgreSQL, repeated reads do not see changes committed by other transactions after that snapshot was established.

PostgreSQL also prevents phantom reads at this isolation level.

### SERIALIZABLE

Provides the strongest isolation.

Concurrent transactions behave as if they were executed in some serial order.

A transaction may fail with a serialization error:

`SQLSTATE 40001`

The application should retry the entire transaction, not just the failed statement.

## 8.5 Concurrency Problems

### Dirty Read

Reading uncommitted data from another transaction.

PostgreSQL prevents dirty reads, even at READ UNCOMMITTED.

### Non-Repeatable Read

Reading the same existing row twice and seeing different committed values.

Possible under READ COMMITTED.

### Phantom Read

Repeating a query and seeing a different set of matching rows because of another transaction's changes.

Possible under READ COMMITTED.

PostgreSQL REPEATABLE READ prevents this through its transaction snapshot.

## 8.6 MVCC

MVCC = Multi-Version Concurrency Control.

PostgreSQL maintains different row versions to support concurrent transactions.

A transaction sees versions according to its snapshot.

Old row versions are eventually cleaned up through VACUUM.

MVCC helps readers and writers work concurrently without every read blocking writes.

## 8.7 Pessimistic Locking

Locks rows before performing sensitive operations.

```sql
BEGIN;

SELECT *
FROM demo_accounts
WHERE id = 1
FOR UPDATE;

UPDATE demo_accounts
SET balance = balance - 500
WHERE id = 1;

COMMIT;
```

`SELECT FOR UPDATE` locks selected rows until transaction completion.

## 8.8 Optimistic Locking

Uses a version column to detect conflicting updates.

Example:

```sql
UPDATE tasks
SET
    title = 'Updated task',
    version = version + 1
WHERE id = 1
AND version = 3;
```

If zero rows are updated, another operation may have changed the version.

The backend can return HTTP 409 Conflict.

Optimistic locking does not require locking the row beforehand.

## 8.9 Deadlocks

A deadlock happens when transactions wait for each other in a circular chain.

Example:

- Transaction A locks row 1 and waits for row 2.
- Transaction B locks row 2 and waits for row 1.

PostgreSQL detects the deadlock and aborts one transaction.

Prevention:

- Lock rows in a consistent order.
- Keep transactions short.
- Avoid unnecessary locks.
- Retry appropriate failed transactions.

---

# 9. Views and Materialized Views

## 9.1 Regular View

A View is a virtual table based on a SQL query.

```sql
CREATE VIEW project_details AS
SELECT
    p.id,
    p.name,
    p.status,
    u.name AS created_by
FROM projects p
JOIN users u
    ON p.created_by = u.id;
```

Query:

```sql
SELECT *
FROM project_details;
```

Important:

- Stores the query definition.
- Does not store a separate copy of the query result.
- Underlying data changes are reflected when queried.
- Useful for reusable queries and simplifying database access.

## 9.2 Materialized View

A materialized View physically stores the result of a query.

Example:

```sql
CREATE MATERIALIZED VIEW project_task_summary AS
SELECT
    p.id AS project_id,
    p.name AS project_name,
    COUNT(t.id) AS total_tasks,
    COUNT(t.id) FILTER (
        WHERE t.status = 'DONE'
    ) AS completed_tasks
FROM projects p
LEFT JOIN tasks t
    ON t.project_id = p.id
GROUP BY p.id, p.name;
```

Query:

```sql
SELECT *
FROM project_task_summary;
```

Unlike a regular View, the stored result does not automatically reflect changes in the underlying tables.

Refresh it:

```sql
REFRESH MATERIALIZED VIEW project_task_summary;
```

### Regular View vs Materialized View

| Feature | View | Materialized View |
|---|---|---|
| Stores query definition | Yes | Yes |
| Stores query result | No | Yes |
| Automatically reflects current base data | Yes | No |
| Refresh needed | No | Yes |
| Can create indexes directly | No | Yes |

Materialized Views are useful for expensive reports and dashboards where slightly stale data is acceptable.

---

# 10. Functions in PostgreSQL

A function stores reusable database logic.

It can accept parameters and return a value.

## 10.1 Creating a Function

```sql
CREATE OR REPLACE FUNCTION get_task_count(
    p_project_id INTEGER
)
RETURNS INTEGER
LANGUAGE SQL
AS $$
    SELECT COUNT(*)::INTEGER
    FROM tasks
    WHERE project_id = p_project_id;
$$;
```

Call it:

```sql
SELECT get_task_count(1);
```

### Understanding the syntax

- `CREATE FUNCTION`: Creates a function.
- `OR REPLACE`: Updates the existing function definition if the same signature exists.
- `p_project_id`: Input parameter.
- `RETURNS INTEGER`: Return type.
- `LANGUAGE SQL`: Function uses SQL.
- `$$`: Delimits the function body.

Important: `CREATE OR REPLACE` cannot change an existing function's return type. That generally requires dropping and recreating it.

## 10.2 PL/pgSQL

PL/pgSQL is PostgreSQL's procedural language.

It supports:

- Variables.
- Conditions.
- Loops.
- Exception handling.
- Multiple SQL statements.

Basic structure:

```sql
CREATE OR REPLACE FUNCTION example()
RETURNS INTEGER
LANGUAGE plpgsql
AS $$
DECLARE
    v_count INTEGER;
BEGIN
    v_count := 10;

    RETURN v_count;
END;
$$;
```

### DECLARE

Defines local variables.

```sql
DECLARE
    v_count INTEGER;
```

Optional if no variables are required.

### BEGIN and END

Define the executable PL/pgSQL block.

They are different from transaction commands `BEGIN` and `COMMIT`.

### Assignment operator

```sql
v_count := 10;
```

`:=` assigns a value to a variable.

`=` is used for comparisons in conditions.

## 10.3 SELECT INTO

Stores query results in variables.

```sql
SELECT COUNT(*)
INTO v_count
FROM tasks
WHERE project_id = p_project_id;
```

This does not create a new database column.

It stores the result in a local variable.

## 10.4 IF / ELSIF / ELSE

```sql
IF v_count = 0 THEN
    RETURN 'No tasks';

ELSIF v_count <= 5 THEN
    RETURN 'Low workload';

ELSE
    RETURN 'High workload';

END IF;
```

Use conditions to control execution.

## 10.5 CASE

Another way to implement conditional logic.

```sql
CASE
    WHEN v_count = 0 THEN
        v_result := 'No tasks';

    WHEN v_count <= 5 THEN
        v_result := 'Low workload';

    ELSE
        v_result := 'High workload';
END CASE;
```

## 10.6 Functions Returning Tables

Functions can return multiple rows and columns.

```sql
CREATE OR REPLACE FUNCTION get_project_tasks(
    p_project_id INTEGER
)
RETURNS TABLE (
    task_id INTEGER,
    task_title VARCHAR(200),
    task_status task_status
)
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY
    SELECT
        t.id,
        t.title,
        t.status
    FROM tasks t
    WHERE t.project_id = p_project_id;
END;
$$;
```

Call:

```sql
SELECT *
FROM get_project_tasks(1);
```

### Important keywords

- `RETURNS TABLE`: Defines output columns and types.
- `RETURN QUERY`: Appends the result rows from a query to the function's output.

## 10.7 Function vs View

| Feature | View | Function |
|---|---|---|
| Reusable logic | Yes | Yes |
| Accepts parameters | No | Yes |
| Returns table-like data | Yes | Can |
| Returns a scalar value | No | Can |
| Procedural logic | No | Yes, with PL/pgSQL |

---

# 11. Stored Procedures

A stored procedure stores reusable database operations.

It is commonly used for operations such as:

- Updating task status.
- Assigning users.
- Updating project details.
- Performing multiple database operations.

Example:

```sql
CREATE OR REPLACE PROCEDURE update_task_status(
    p_task_id INTEGER,
    p_status task_status
)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE tasks
    SET
        status = p_status,
        updated_at = CURRENT_TIMESTAMP
    WHERE id = p_task_id;
END;
$$;
```

Call:

```sql
CALL update_task_status(1, 'DONE');
```

Verify:

```sql
SELECT id, title, status
FROM tasks
WHERE id = 1;
```

### Function vs Procedure

| Feature | Function | Procedure |
|---|---|---|
| Call syntax | SELECT | CALL |
| Return value | Yes | Not required |
| Main purpose | Retrieve or calculate | Perform operations |
| Parameters | Yes | Yes |

Important: PostgreSQL procedures can also have OUT and INOUT parameters. Procedures have transaction-control capabilities in certain calling contexts, unlike functions.

---

# 12. Triggers

A trigger automatically executes database logic when a specified event occurs.

Examples:

- Automatically update `updated_at`.
- Log changes.
- Validate data.
- Maintain audit records.

## 12.1 Trigger Function

A trigger requires a special function returning `TRIGGER`.

Example:

```sql
CREATE OR REPLACE FUNCTION update_task_timestamp()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.updated_at := CURRENT_TIMESTAMP;

    RETURN NEW;
END;
$$;
```

### NEW and OLD

- `NEW`: New row being inserted or updated.
- `OLD`: Previous row being updated or deleted.

## 12.2 Create a Trigger

```sql
CREATE TRIGGER trg_update_task_timestamp
BEFORE UPDATE ON tasks
FOR EACH ROW
EXECUTE FUNCTION update_task_timestamp();
```

### Understanding the syntax

| Syntax | Meaning |
|---|---|
| BEFORE UPDATE | Runs before the update |
| ON tasks | Trigger is attached to tasks |
| FOR EACH ROW | Runs for each affected row |
| EXECUTE FUNCTION | Calls the trigger function |

## 12.3 BEFORE vs AFTER

| Trigger | Typical use |
|---|---|
| BEFORE INSERT | Modify or validate incoming row |
| BEFORE UPDATE | Modify updated row |
| AFTER INSERT | Audit or log insertion |
| AFTER UPDATE | Audit or log updates |
| AFTER DELETE | Record deletion |

A BEFORE trigger can modify `NEW` before the row is saved.

An AFTER trigger runs after the operation.

## 12.4 Audit Logging Example

Create an audit table:

```sql
CREATE TABLE task_audit (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    task_id INTEGER,
    old_status task_status,
    new_status task_status,
    changed_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

Trigger function:

```sql
CREATE OR REPLACE FUNCTION log_task_status_change()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF OLD.status IS DISTINCT FROM NEW.status THEN

        INSERT INTO task_audit (
            task_id,
            old_status,
            new_status
        )
        VALUES (
            NEW.id,
            OLD.status,
            NEW.status
        );

    END IF;

    RETURN NEW;
END;
$$;
```

Trigger:

```sql
CREATE TRIGGER trg_task_status_audit
AFTER UPDATE ON tasks
FOR EACH ROW
EXECUTE FUNCTION log_task_status_change();
```

Important:

`IS DISTINCT FROM` compares values safely even when NULL is involved.

The audit insertion happens within the same transaction as the original update. If the transaction rolls back, the audit insertion rolls back too.

---

# 13. Exception Handling

PL/pgSQL supports exception handling using the EXCEPTION block.

Example:

```sql
CREATE OR REPLACE FUNCTION safe_task_count(
    p_project_id INTEGER
)
RETURNS INTEGER
LANGUAGE plpgsql
AS $$
DECLARE
    v_count INTEGER;
BEGIN
    SELECT COUNT(*)
    INTO v_count
    FROM tasks
    WHERE project_id = p_project_id;

    RETURN v_count;

EXCEPTION
    WHEN OTHERS THEN
        RAISE NOTICE 'Something went wrong: %', SQLERRM;
        RETURN -1;
END;
$$;
```

### Important keywords

| Keyword | Meaning |
|---|---|
| EXCEPTION | Starts error-handling section |
| WHEN OTHERS | Catches most errors |
| SQLERRM | Returns error message |
| RAISE NOTICE | Displays informational message |

Important backend consideration:

Avoid blindly catching every error and returning a default value.

This can hide real database failures.

Handle expected errors specifically and allow unexpected errors to propagate when appropriate.

---

# 14. JSON and JSONB

JSON stands for JavaScript Object Notation.

It is a text-based data format used to represent structured information.

Example:

```json
{
    "theme": "dark",
    "notifications": true,
    "language": "en"
}
```

JSON looks like a JavaScript object, but JSON itself is a data format.

## 14.1 JSON vs JavaScript Object vs Python Dictionary

JavaScript object:

```javascript
const preferences = {
    theme: "dark",
    notifications: true
};
```

JSON:

```json
{
    "theme": "dark",
    "notifications": true
}
```

Python dictionary:

```python
preferences = {
    "theme": "dark",
    "notifications": True
}
```

Differences:

- JSON requires double quotes around keys and string values.
- JavaScript objects can have unquoted keys.
- Python dictionaries use Python syntax and values.
- JSON does not support functions, undefined or comments.

## 14.2 JSON vs JSONB

| JSON | JSONB |
|---|---|
| Stores JSON text | Stores processed binary representation |
| Preserves input text formatting and key order | Does not preserve whitespace or key order |
| Less efficient for repeated processing | Generally more efficient for querying |
| Limited indexing support | Supports GIN indexing |

JSONB is generally preferred when JSON data needs to be queried or filtered.

## 14.3 Create a JSONB Column

```sql
CREATE TABLE user_preferences (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    preferences JSONB
);
```

Insert:

```sql
INSERT INTO user_preferences (user_id, preferences)
VALUES (
    1,
    '{
        "theme": "dark",
        "notifications": true,
        "language": "en"
    }'
);
```

## 14.4 Extract JSON Values

`->` returns a JSON value.

```sql
SELECT preferences -> 'theme'
FROM user_preferences;
```

Output:

```json
"dark"
```

`->>` returns text.

```sql
SELECT preferences ->> 'theme'
FROM user_preferences;
```

Output:

```text
dark
```

Remember:

| Operator | Returns |
|---|---|
| `->` | JSON / JSONB |
| `->>` | Text |

## 14.5 Filter JSONB

```sql
SELECT *
FROM user_preferences
WHERE preferences ->> 'theme' = 'dark';
```

## 14.6 Check Key Existence

`?` checks whether a key exists at the top level.

```sql
SELECT *
FROM user_preferences
WHERE preferences ? 'theme';
```

## 14.7 JSONB Containment

`@>` checks whether one JSONB value contains another JSONB structure.

```sql
SELECT *
FROM user_preferences
WHERE preferences @> '{"theme": "dark"}';
```

## 14.8 Update JSONB

Use `jsonb_set()`.

```sql
UPDATE user_preferences
SET preferences = jsonb_set(
    preferences,
    '{theme}',
    '"light"'
)
WHERE user_id = 1;
```

Notice that `"light"` is passed as a JSON string value, hence the nested quotes.

## 14.9 JSON Arrays

JSON can store arrays.

```json
{
    "sports": ["cricket", "badminton"]
}
```

Add an array:

```sql
UPDATE user_preferences
SET preferences = jsonb_set(
    preferences,
    '{sports}',
    '["cricket", "badminton"]'
)
WHERE user_id = 1;
```

Access the first array element:

```sql
SELECT preferences -> 'sports' -> 0
FROM user_preferences;
```

Output:

```json
"cricket"
```

Get it as text:

```sql
SELECT preferences -> 'sports' ->> 0
FROM user_preferences;
```

Output:

```text
cricket
```

JSON array indexes start at 0.

## 14.10 Important JSONB Operators

| Operator | Purpose |
|---|---|
| `->` | Extract JSON value |
| `->>` | Extract text |
| `?` | Check top-level key existence |
| `@>` | Check containment |
| `jsonb_set()` | Update a JSONB value |

For now, these fundamentals are sufficient for backend development.

---

# 15. Important PostgreSQL Commands

Useful commands when working with psql.

| Command | Purpose |
|---|---|
| `\l` | List databases |
| `\c database_name` | Connect to database |
| `\dt` | List tables |
| `\d table_name` | Describe table |
| `\df` | List functions |
| `\dp` | Show access privileges |
| `\di` | List indexes |
| `\r` | Reset query buffer |
| `\q` | Exit psql |

Connect to our database:

```sql
\c task_management
```

---

# 16. Our Practice Database

We used the following core tables in our project-management database:

1. users
2. projects
3. project_members
4. tasks
5. task_assignees
6. comments

Important relationships:

- A user can create multiple projects.
- A project can contain multiple tasks.
- A project can have multiple members.
- A user can belong to multiple projects.
- A task can have multiple assignees.
- A user can be assigned multiple tasks.
- A task can contain multiple comments.


---

