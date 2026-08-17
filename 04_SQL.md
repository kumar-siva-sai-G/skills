# SQL: Comprehensive Guide

## 1. Overview

SQL (Structured Query Language) is the standard language for managing and querying relational databases. It's fundamental for nearly every software engineer's toolkit.

**Key Facts:**
- Standardized language (ANSI SQL)
- Used by 99% of databases
- Critical for backend, data engineering, DevOps roles
- Age: ~50 years (created 1970s)

---

## 2. Core Concepts

### 2.1 Basic SELECT Queries
```sql
-- Simple SELECT
SELECT name, email FROM users;

-- With conditions
SELECT * FROM users WHERE age > 25;

-- Multiple conditions
SELECT * FROM users WHERE age > 25 AND city = 'NYC';

-- OR condition
SELECT * FROM users WHERE age > 25 OR age < 18;

-- IN clause
SELECT * FROM users WHERE status IN ('active', 'pending');

-- LIKE pattern matching
SELECT * FROM users WHERE name LIKE 'A%';  -- Starts with A
SELECT * FROM users WHERE name LIKE '%son';  -- Ends with son
SELECT * FROM users WHERE name LIKE '%john%';  -- Contains john

-- BETWEEN
SELECT * FROM users WHERE age BETWEEN 25 AND 35;

-- ORDER BY
SELECT * FROM users ORDER BY age DESC LIMIT 10;

-- DISTINCT
SELECT DISTINCT city FROM users;
```

### 2.2 Aggregate Functions
```sql
-- COUNT
SELECT COUNT(*) FROM users;
SELECT COUNT(DISTINCT city) FROM users;

-- SUM, AVG, MIN, MAX
SELECT 
    SUM(salary) as total_salary,
    AVG(salary) as avg_salary,
    MIN(salary) as min_salary,
    MAX(salary) as max_salary
FROM employees;

-- GROUP BY
SELECT department, COUNT(*) as employee_count
FROM employees
GROUP BY department;

-- HAVING (filter after GROUP BY)
SELECT department, COUNT(*) as employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) > 5;
```

### 2.3 JOINs
```sql
-- INNER JOIN (only matching rows)
SELECT u.name, o.order_id
FROM users u
INNER JOIN orders o ON u.id = o.user_id;

-- LEFT JOIN (all from left table)
SELECT u.name, o.order_id
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;

-- RIGHT JOIN (all from right table)
SELECT u.name, o.order_id
FROM users u
RIGHT JOIN orders o ON u.id = o.user_id;

-- FULL OUTER JOIN (all rows)
SELECT u.name, o.order_id
FROM users u
FULL OUTER JOIN orders o ON u.id = o.user_id;

-- CROSS JOIN (Cartesian product)
SELECT u.name, p.product_id
FROM users u
CROSS JOIN products p;

-- Multiple JOINs
SELECT u.name, o.order_id, p.product_name
FROM users u
JOIN orders o ON u.id = o.user_id
JOIN order_items oi ON o.id = oi.order_id
JOIN products p ON oi.product_id = p.id;
```

### 2.4 Subqueries
```sql
-- Subquery in SELECT
SELECT name, age, (SELECT AVG(age) FROM users) as avg_age
FROM users;

-- Subquery in WHERE
SELECT * FROM users 
WHERE age > (SELECT AVG(age) FROM users);

-- Subquery with IN
SELECT * FROM users
WHERE id IN (SELECT user_id FROM orders WHERE total > 100);

-- Correlated subquery
SELECT u.name, (SELECT COUNT(*) FROM orders o WHERE o.user_id = u.id) as order_count
FROM users u;
```

### 2.5 Data Modification
```sql
-- INSERT
INSERT INTO users (name, email, age) 
VALUES ('Alice', 'alice@example.com', 25);

-- INSERT multiple rows
INSERT INTO users (name, email, age) VALUES
('Bob', 'bob@example.com', 30),
('Charlie', 'charlie@example.com', 35);

-- INSERT from SELECT
INSERT INTO users_archive 
SELECT * FROM users WHERE created_at < '2023-01-01';

-- UPDATE
UPDATE users SET age = 26 WHERE name = 'Alice';

-- UPDATE with calculation
UPDATE employees SET salary = salary * 1.1 WHERE department = 'Sales';

-- DELETE
DELETE FROM users WHERE age < 18;

-- DELETE all (dangerous!)
DELETE FROM users;  -- Use with caution!
```

### 2.6 Transactions
```sql
-- ACID transactions
BEGIN TRANSACTION;

UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

COMMIT;  -- or ROLLBACK if error

-- Savepoints
BEGIN;
INSERT INTO users VALUES (...);
SAVEPOINT sp1;
INSERT INTO users VALUES (...);
ROLLBACK TO sp1;  -- Undo only last insert
COMMIT;
```

### 2.7 Indexes
```sql
-- Create index
CREATE INDEX idx_email ON users(email);

-- Composite index
CREATE INDEX idx_user_created ON users(user_id, created_at);

-- Unique index
CREATE UNIQUE INDEX idx_email_unique ON users(email);

-- Full-text index (for searching)
CREATE FULLTEXT INDEX idx_description ON products(description);

-- View indexes
SHOW INDEXES FROM users;

-- Drop index
DROP INDEX idx_email ON users;
```

### 2.8 Views
```sql
-- Create view
CREATE VIEW active_users AS
SELECT * FROM users WHERE status = 'active';

-- Use view
SELECT * FROM active_users;

-- Update view (if underlying table updated)
ALTER VIEW active_users AS
SELECT * FROM users WHERE status = 'active' AND age > 18;

-- Drop view
DROP VIEW active_users;
```

### 2.9 Window Functions
```sql
-- ROW_NUMBER (ranking)
SELECT name, salary, 
       ROW_NUMBER() OVER (ORDER BY salary DESC) as rank
FROM employees;

-- RANK (with ties)
SELECT name, salary,
       RANK() OVER (ORDER BY salary DESC) as rank
FROM employees;

-- DENSE_RANK (no gaps)
SELECT name, salary,
       DENSE_RANK() OVER (ORDER BY salary DESC) as rank
FROM employees;

-- Running total
SELECT name, salary,
       SUM(salary) OVER (ORDER BY hire_date) as running_total
FROM employees;

-- Partitioned window
SELECT name, department, salary,
       AVG(salary) OVER (PARTITION BY department) as dept_avg
FROM employees;
```

---

## 3. How It Works

### Query Execution Order:
1. **FROM** - Determine table(s)
2. **WHERE** - Filter rows
3. **GROUP BY** - Group data
4. **HAVING** - Filter groups
5. **SELECT** - Choose columns
6. **ORDER BY** - Sort results
7. **LIMIT** - Limit rows

### 3.2 Query Optimization
```sql
-- Bad query (full table scan)
SELECT * FROM orders WHERE order_date LIKE '%2024%';

-- Good query (can use index on order_date)
SELECT * FROM orders WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01';

-- Explain plan
EXPLAIN SELECT * FROM users WHERE id = 1;
EXPLAIN ANALYZE SELECT * FROM users WHERE age > 25;
```

---

## 4. Practical Examples

### Example 1: E-commerce Database
```sql
-- Schema
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    price DECIMAL(10, 2),
    stock INT
);

CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    order_date TIMESTAMP,
    total DECIMAL(10, 2),
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE order_items (
    id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT,
    product_id INT,
    quantity INT,
    price DECIMAL(10, 2),
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);

-- Find top 10 customers by total spending
SELECT u.name, SUM(o.total) as total_spent
FROM users u
JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.name
ORDER BY total_spent DESC
LIMIT 10;
```

### Example 2: Analytics Query
```sql
-- Monthly revenue with growth rate
SELECT 
    DATE_TRUNC('month', order_date) as month,
    SUM(total) as revenue,
    LAG(SUM(total)) OVER (ORDER BY DATE_TRUNC('month', order_date)) as prev_month_revenue,
    ROUND(((SUM(total) - LAG(SUM(total)) OVER (ORDER BY DATE_TRUNC('month', order_date))) / LAG(SUM(total)) OVER (ORDER BY DATE_TRUNC('month', order_date)) * 100), 2) as growth_pct
FROM orders
GROUP BY month
ORDER BY month DESC;
```

### Example 3: Data Cleaning
```sql
-- Remove duplicate emails (keep newest)
DELETE FROM users u1
WHERE EXISTS (
    SELECT 1 FROM users u2
    WHERE u1.email = u2.email
    AND u1.id < u2.id
);

-- Fix data type consistency
UPDATE users SET created_at = STR_TO_DATE(created_at, '%d/%m/%Y')
WHERE created_at LIKE '%/%/%';
```

---

## 5. Architecture & Design

### 5.1 Normalization
```sql
-- 1NF: Atomic values
-- BAD: tags as comma-separated string
CREATE TABLE posts (
    id INT,
    title VARCHAR(100),
    tags VARCHAR(255)  -- "python,sql,database"
);

-- GOOD: Separate table
CREATE TABLE post_tags (
    post_id INT,
    tag VARCHAR(50),
    FOREIGN KEY (post_id) REFERENCES posts(id)
);

-- 2NF: Remove partial dependencies
-- 3NF: Remove transitive dependencies
-- BCNF: Even stricter normalization
```

### 5.2 Denormalization (for performance)
```sql
-- Sometimes duplicate data for speed
CREATE TABLE user_stats (
    user_id INT PRIMARY KEY,
    name VARCHAR(100),  -- Duplicated from users
    total_orders INT,
    total_spending DECIMAL(10, 2)
);

-- Update via triggers or batch jobs
CREATE TRIGGER update_user_stats
AFTER INSERT ON orders
FOR EACH ROW
BEGIN
    UPDATE user_stats 
    SET total_orders = total_orders + 1,
        total_spending = total_spending + NEW.total
    WHERE user_id = NEW.user_id;
END;
```

---

## 6. Pros & Cons

### ✅ Pros
- **Standardized**: Works across all relational databases
- **Powerful**: Complex queries with subqueries, joins, aggregations
- **Reliable**: ACID compliance ensures data integrity
- **Scalable**: Can handle millions of records efficiently with proper indexing
- **Mature**: 50+ years of development and optimization

### ❌ Cons
- **Schema rigidity**: Changes require migrations
- **Joins are expensive**: Complex queries can be slow
- **Not ideal for hierarchical data**: Requires multiple tables
- **Scaling challenges**: Horizontal scaling requires sharding
- **Learning curve**: SQL has steep learning curve for advanced features

---

## 7. Alternatives & Comparisons

| Aspect | SQL (MySQL) | MongoDB | PostgreSQL | DynamoDB |
|--------|-------------|---------|------------|----------|
| **Data Model** | Relational | Document | Relational | Key-Value |
| **Scaling** | Vertical | Horizontal | Vertical | Horizontal |
| **Schema** | Fixed | Flexible | Fixed | Flexible |
| **Queries** | Powerful | Limited | Very powerful | Simple |
| **ACID** | Full support | Partial (4.0+) | Full support | Limited |
| **Cost** | Low-Medium | Low-Medium | Low-Medium | Higher |

### When to use SQL:
✅ Structured data with relationships
✅ Complex queries and reporting
✅ Data integrity is critical
✅ ACID compliance needed

### When to use NoSQL:
✅ Unstructured/semi-structured data
✅ Horizontal scaling required
✅ Flexibility needed
✅ Real-time analytics

---

## 8. Common Interview Questions

### Q1: Explain the difference between INNER JOIN and LEFT JOIN
**Answer:**
- **INNER JOIN**: Returns only rows where join condition matches in both tables
- **LEFT JOIN**: Returns all rows from left table, matching rows from right table (NULLs for non-matches)

### Q2: What are indexes and when should you use them?
**Answer:** Indexes speed up searches on specific columns but slow down INSERT/UPDATE. Use on frequently searched columns (WHERE clause) and foreign keys.

### Q3: Explain normalization and its forms
**Answer:**
- **1NF**: Atomic values, no repeating groups
- **2NF**: 1NF + no partial dependencies
- **3NF**: 2NF + no transitive dependencies
- **BCNF**: Every determinant is a candidate key

### Q4: What's the difference between WHERE and HAVING?
**Answer:**
- **WHERE**: Filters rows before GROUP BY
- **HAVING**: Filters groups after GROUP BY

### Q5: How do you find duplicate records?
**Answer:**
```sql
SELECT column, COUNT(*) FROM table
GROUP BY column
HAVING COUNT(*) > 1;
```

### Q6: Explain UNION vs. UNION ALL
**Answer:**
- **UNION**: Removes duplicates
- **UNION ALL**: Keeps all rows including duplicates (faster)

### Q7: What are transactions and why are they important?
**Answer:** Transactions ensure ACID properties. All operations complete or all roll back, preventing partial updates.

### Q8: How do you optimize a slow query?
**Answer:** Use EXPLAIN, add indexes, avoid subqueries in SELECT, use JOINs instead of subqueries, denormalize if needed.

### Q9: What's the difference between DELETE and TRUNCATE?
**Answer:**
- **DELETE**: Slower, generates rollback logs, triggers fire, can use WHERE
- **TRUNCATE**: Faster, doesn't generate logs, no triggers, no WHERE clause

### Q10: Explain window functions
**Answer:** Window functions perform calculations across rows (ranking, running totals) without grouping. Use OVER() clause to define window.

---

## 9. Quick Reference Checklist

- [ ] Basic SELECT, WHERE, ORDER BY, LIMIT
- [ ] JOINs (INNER, LEFT, RIGHT, FULL, CROSS)
- [ ] Aggregate functions (COUNT, SUM, AVG, MIN, MAX)
- [ ] GROUP BY and HAVING
- [ ] Subqueries and CTEs (Common Table Expressions)
- [ ] Window functions (ROW_NUMBER, RANK, LAG, LEAD)
- [ ] INSERT, UPDATE, DELETE, UPSERT
- [ ] Indexes and query optimization
- [ ] Transactions and ACID properties
- [ ] Normalization and schema design

---

## 10. Real-World Case Studies

### Case Study: Facebook
- Handles billions of queries daily
- Uses MySQL with sharding
- Custom optimization for social graphs

### Case Study: Amazon
- DynamoDB for massive scale
- SQL for structured data
- Hybrid approach for different needs

---

## 11. Resources

- MySQL Documentation: https://dev.mysql.com/doc/
- PostgreSQL Documentation: https://www.postgresql.org/docs/
- SQL Tutorials: LeetCode SQL, HackerRank SQL
- Books: "Learning SQL" by Alan Beaulieu

---

**Interview Readiness: 10/10** (Critical for all roles)
**Difficulty: Medium** (Easy basics, hard advanced)
**Most Asked In:** Backend, Data Engineering, Database Design rounds
