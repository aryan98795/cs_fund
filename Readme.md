# 📚 Top 100 DBMS Interview Questions & Answers

> A comprehensive collection of the most frequently asked Database Management System (DBMS) interview questions with detailed answers.

---

## Table of Contents

1. [Basic DBMS Questions](#1-basic-dbms-questions)
2. [Database Architecture](#2-database-architecture)
3. [Data Models](#3-data-models)
4. [SQL & Queries](#4-sql--queries)
5. [Normalization](#5-normalization)
6. [Joins](#6-joins)
7. [Indexes & Performance](#7-indexes--performance)
8. [Transactions & Concurrency](#8-transactions--concurrency)
9. [Advanced Concepts](#9-advanced-concepts)
10. [DBMS Tools & Technologies](#10-dbms-tools--technologies)

---

## 1. Basic DBMS Questions

### Q1. What is DBMS?
**Answer:** DBMS (Database Management System) is a software system used to create, manage, and administer databases. It provides an interface for users to define, construct, manipulate, and share databases among various users and applications. Examples include MySQL, PostgreSQL, Oracle, SQL Server, and MongoDB.

### Q2. What is a Database?
**Answer:** A database is an organized collection of structured data stored electronically, typically in a computer system. It is designed to allow efficient insertion, retrieval, updating, and deletion of data while ensuring data integrity, security, and consistency.

### Q3. What is the difference between DBMS and RDBMS?
**Answer:**
| DBMS | RDBMS |
|------|-------|
| Stores data as files | Stores data in tables |
| No relationship between data | Relationships between tables |
| No ACID properties | Supports ACID properties |
| Examples: XML, file systems | Examples: MySQL, Oracle, SQL Server |
| Handles small amounts of data | Handles large amounts of data |

### Q4. What is SQL?
**Answer:** SQL (Structured Query Language) is a standard programming language used to communicate with and manipulate databases. It is used for tasks such as querying data, inserting records, updating records, deleting records, creating and modifying database schemas, and managing access control.

### Q5. What are the types of DBMS?
**Answer:**
1. **Hierarchical DBMS** – data organized in a tree-like structure (e.g., IBM IMS).
2. **Network DBMS** – data organized as a graph with many-to-many relationships.
3. **Relational DBMS (RDBMS)** – data stored in tables with relationships (e.g., MySQL, Oracle).
4. **Object-Oriented DBMS** – data stored as objects (e.g., ObjectDB).
5. **NoSQL DBMS** – non-relational, document/key-value/graph-based (e.g., MongoDB, Cassandra).

### Q6. What is a primary key?
**Answer:** A primary key is a column or set of columns that uniquely identifies each row in a table. It cannot contain NULL values and must contain unique values. A table can have only one primary key.

### Q7. What is a foreign key?
**Answer:** A foreign key is a column or set of columns in one table that references the primary key of another table. It establishes a relationship between two tables and enforces referential integrity.

### Q8. What is a candidate key?
**Answer:** A candidate key is a column or set of columns that can uniquely identify a row in a table. A table can have multiple candidate keys, and one of them is chosen as the primary key.

### Q9. What is a super key?
**Answer:** A super key is a set of one or more columns that can uniquely identify a row in a table. It is a superset of candidate keys—every candidate key is a super key, but not every super key is a candidate key (as it may contain redundant columns).

### Q10. What is a composite key?
**Answer:** A composite key is a primary key that consists of two or more columns combined to uniquely identify a row in a table. It is used when no single column can serve as a unique identifier.

### Q11. What is an alternate key?
**Answer:** An alternate key is a candidate key that is not selected as the primary key. It can still uniquely identify records but is not used as the main key for the table.

### Q12. What is a unique key?
**Answer:** A unique key ensures that all values in a column (or set of columns) are unique across the table. Unlike a primary key, a unique key allows one NULL value (in most databases). A table can have multiple unique keys.

---

## 2. Database Architecture

### Q13. What are the three levels of database architecture (ANSI-SPARC)?
**Answer:**
1. **External Level (View Level):** The user's view of the database, showing only relevant data.
2. **Conceptual Level (Logical Level):** Describes what data is stored and the relationships between data, independent of physical storage.
3. **Internal Level (Physical Level):** Describes how data is physically stored in the database.

### Q14. What is data independence?
**Answer:** Data independence is the ability to modify the database schema at one level without affecting the schema at the next higher level. There are two types:
- **Physical Data Independence:** Change in physical storage does not affect the conceptual level.
- **Logical Data Independence:** Change in the conceptual schema does not affect the external schema.

### Q15. What is a schema?
**Answer:** A schema is the overall design or structure of a database. It defines how data is organized, including tables, fields, relationships, views, indexes, and constraints.

### Q16. What is an instance in DBMS?
**Answer:** An instance is the actual data stored in the database at a particular moment in time. While the schema (structure) is fixed, the instance changes as data is inserted, updated, or deleted.

### Q17. What is the difference between logical and physical schema?
**Answer:**
- **Logical Schema:** Describes the logical structure of the database—tables, views, relationships. It is independent of how data is stored.
- **Physical Schema:** Describes how data is physically stored on storage devices—file organization, indexes, storage paths.

### Q18. What is a data dictionary?
**Answer:** A data dictionary is a centralized repository of information about data—metadata. It contains descriptions of data elements, their relationships, data types, constraints, and other relevant information about the database.

### Q19. What is a DBMS catalog?
**Answer:** The DBMS catalog (or system catalog) is a collection of tables and views that store metadata about the database, such as table definitions, column definitions, indexes, constraints, and user privileges.

---

## 3. Data Models

### Q20. What is a data model?
**Answer:** A data model is a conceptual representation of data structures and relationships required by a database. It defines how data is organized, how data is connected, and what constraints are applied. Types include hierarchical, network, relational, entity-relationship, and object-oriented models.

### Q21. What is the Entity-Relationship (ER) model?
**Answer:** The ER model is a high-level conceptual data model that represents the real-world scenario as entities, attributes, and relationships. It uses ER diagrams to visually depict the database design.

### Q22. What is an entity?
**Answer:** An entity is a real-world object or concept that exists independently and can be identified uniquely. Examples: Student, Employee, Product. Entities become tables in the relational model.

### Q23. What is an attribute? What are its types?
**Answer:** An attribute is a property or characteristic of an entity. Types include:
- **Simple attribute:** Cannot be divided further (e.g., age).
- **Composite attribute:** Can be divided into sub-parts (e.g., full name → first, last).
- **Single-valued attribute:** Has one value (e.g., SSN).
- **Multi-valued attribute:** Has multiple values (e.g., phone numbers).
- **Derived attribute:** Computed from other attributes (e.g., age from DOB).
- **Key attribute:** Uniquely identifies an entity.

### Q24. What is a relationship in ER model? What are its types?
**Answer:** A relationship is an association between two or more entities. Types based on cardinality:
- **One-to-One (1:1):** One entity of A is associated with one entity of B.
- **One-to-Many (1:N):** One entity of A is associated with many entities of B.
- **Many-to-One (N:1):** Many entities of A are associated with one entity of B.
- **Many-to-Many (M:N):** Many entities of A are associated with many entities of B.

### Q25. What is cardinality?
**Answer:** Cardinality refers to the number of times one entity is associated with another entity in a relationship. It defines the maximum number of relationships an entity can participate in.

### Q26. What is participation constraint?
**Answer:** Participation constraints define whether the participation of an entity in a relationship is mandatory or optional:
- **Total participation:** Every entity must participate in the relationship (represented by double lines).
- **Partial participation:** An entity may or may not participate (represented by single lines).

---

## 4. SQL & Queries

### Q27. What are the subsets of SQL?
**Answer:**
1. **DDL (Data Definition Language):** CREATE, ALTER, DROP, TRUNCATE.
2. **DML (Data Manipulation Language):** INSERT, UPDATE, DELETE.
3. **DQL (Data Query Language):** SELECT.
4. **DCL (Data Control Language):** GRANT, REVOKE.
5. **TCL (Transaction Control Language):** COMMIT, ROLLBACK, SAVEPOINT.

### Q28. What is the difference between DELETE and TRUNCATE?
**Answer:**
| DELETE | TRUNCATE |
|--------|----------|
| DML command | DDL command |
| Can use WHERE clause | Cannot use WHERE clause |
| Removes rows one by one | Removes all rows at once |
| Can be rolled back | Cannot be rolled back (in most DBs) |
| Slower | Faster |
| Fires triggers | Does not fire triggers |

### Q29. What is the difference between DROP and TRUNCATE?
**Answer:**
- **DROP:** Removes the entire table structure, data, indexes, and constraints. Cannot be rolled back.
- **TRUNCATE:** Removes all rows from the table but keeps the structure intact. Faster than DELETE.

### Q30. What is the difference between WHERE and HAVING?
**Answer:**
| WHERE | HAVING |
|-------|--------|
| Filters rows before grouping | Filters groups after grouping |
| Cannot be used with aggregate functions | Can be used with aggregate functions |
| Used with SELECT, UPDATE, DELETE | Used with GROUP BY |
| Applied before GROUP BY | Applied after GROUP BY |

### Q31. What is the difference between UNION and UNION ALL?
**Answer:**
- **UNION:** Combines result sets of two queries and removes duplicate rows.
- **UNION ALL:** Combines result sets of two queries and keeps all duplicates. It is faster than UNION.

### Q32. What is the difference between IN and EXISTS?
**Answer:**
- **IN:** Compares a value with a list of values returned by a subquery. Evaluates the entire subquery first.
- **EXISTS:** Checks whether a subquery returns any rows. Stops as soon as a match is found, generally more efficient for large datasets.

### Q33. What is a subquery?
**Answer:** A subquery (nested query or inner query) is a query embedded within another query. It is used to return data that will be used as a condition in the main (outer) query. Types: scalar, correlated, and non-correlated subqueries.

### Q34. What is a correlated subquery?
**Answer:** A correlated subquery is a subquery that depends on the outer query for its values. It is executed repeatedly, once for each row processed by the outer query.

### Q35. What is the difference between clustered and non-clustered index?
**Answer:**
| Clustered Index | Non-Clustered Index |
|-----------------|---------------------|
| Alters physical order of data | Does not alter physical order |
| One per table | Multiple per table |
| Faster for range queries | Faster for specific lookups |
| Stores data at leaf level | Stores pointers at leaf level |

### Q36. What is a view in SQL?
**Answer:** A view is a virtual table based on the result set of a SQL query. It does not store data physically (unless materialized). Views are used to simplify complex queries, provide data security, and present data in a specific format.

### Q37. What is a materialized view?
**Answer:** A materialized view is a database object that stores the result of a query physically, unlike a regular view. It must be refreshed to reflect changes in the underlying data. It is useful for improving query performance on large datasets.

### Q38. What are aggregate functions in SQL?
**Answer:** Aggregate functions perform a calculation on a set of values and return a single value. Common aggregate functions:
- `COUNT()` – counts number of rows.
- `SUM()` – returns the sum of values.
- `AVG()` – returns the average value.
- `MIN()` – returns the minimum value.
- `MAX()` – returns the maximum value.

### Q39. What are scalar functions in SQL?
**Answer:** Scalar functions operate on a single value and return a single value. Examples:
- `UPPER()`, `LOWER()` – convert case.
- `LENGTH()` / `LEN()` – return string length.
- `ROUND()` – rounds a number.
- `SUBSTRING()` – extracts part of a string.
- `NOW()` – returns current date and time.

### Q40. What is the GROUP BY clause?
**Answer:** The GROUP BY clause groups rows that have the same values into summary rows. It is typically used with aggregate functions to produce summary reports. Example:
```sql
SELECT department, COUNT(*) FROM employees GROUP BY department;
```

### Q41. What is the ORDER BY clause?
**Answer:** The ORDER BY clause is used to sort the result set in ascending (ASC) or descending (DESC) order based on one or more columns. Example:
```sql
SELECT * FROM employees ORDER BY salary DESC;
```

### Q42. What is the DISTINCT keyword?
**Answer:** The DISTINCT keyword is used to remove duplicate rows from the result set and return only unique values. Example:
```sql
SELECT DISTINCT department FROM employees;
```

### Q43. What is the LIKE operator?
**Answer:** The LIKE operator is used for pattern matching in string values. It uses wildcards:
- `%` matches zero or more characters.
- `_` matches exactly one character.
Example:
```sql
SELECT * FROM employees WHERE name LIKE 'A%';
```

### Q44. What is COALESCE in SQL?
**Answer:** COALESCE is a function that returns the first non-NULL value from a list of expressions. It is commonly used to handle NULL values. Example:
```sql
SELECT COALESCE(phone, email, 'No contact') FROM employees;
```

### Q45. What is the difference between CHAR and VARCHAR?
**Answer:**
- **CHAR:** Fixed-length character data type. Always allocates the specified number of characters, padding with spaces. Best for data of consistent length.
- **VARCHAR:** Variable-length character data type. Stores only the actual characters plus a small overhead. More space-efficient for varying lengths.

---

## 5. Normalization

### Q46. What is normalization?
**Answer:** Normalization is the process of organizing data in a database to reduce redundancy and improve data integrity. It involves dividing large tables into smaller, related tables and defining relationships between them using normal forms.

### Q47. What is denormalization?
**Answer:** Denormalization is the process of intentionally adding redundancy to a normalized database to improve read performance. It combines tables or adds redundant data to reduce the need for complex joins, trading off write performance and storage for faster reads.

### Q48. What is 1NF (First Normal Form)?
**Answer:** A table is in 1NF if:
1. Each column contains atomic (indivisible) values.
2. Each row is unique (has a primary key).
3. No repeating groups or arrays.

### Q49. What is 2NF (Second Normal Form)?
**Answer:** A table is in 2NF if:
1. It is in 1NF.
2. Every non-prime attribute is fully functionally dependent on the primary key (no partial dependency on composite keys).

### Q50. What is 3NF (Third Normal Form)?
**Answer:** A table is in 3NF if:
1. It is in 2NF.
2. No transitive dependency exists—i.e., non-prime attributes are not dependent on other non-prime attributes. (Every non-prime attribute is directly dependent on the primary key.)

### Q51. What is BCNF (Boyce-Codd Normal Form)?
**Answer:** A table is in BCNF if:
1. It is in 3NF.
2. For every functional dependency (X → Y), X must be a super key. BCNF is a stricter version of 3NF, addressing anomalies that 3NF does not handle.

### Q52. What is 4NF (Fourth Normal Form)?
**Answer:** A table is in 4NF if:
1. It is in BCNF.
2. It has no multi-valued dependencies. A multi-valued dependency occurs when two attributes in a table are independent of each other but both depend on a third attribute.

### Q53. What are functional dependencies?
**Answer:** A functional dependency is a relationship between two attributes or sets of attributes in a table, where the value of one attribute (determinant) determines the value of another attribute (dependent). Written as X → Y, meaning X determines Y.

### Q54. What is partial dependency?
**Answer:** Partial dependency occurs when a non-prime attribute depends on only a part of a composite primary key, rather than the entire key. This violates 2NF.

### Q55. What is transitive dependency?
**Answer:** Transitive dependency occurs when a non-prime attribute depends on another non-prime attribute rather than directly on the primary key. For example, if A → B and B → C, then A → C transitively. This violates 3NF.

---

## 6. Joins

### Q56. What is a JOIN in SQL?
**Answer:** A JOIN is used to combine rows from two or more tables based on a related column between them. Joins are essential for querying data spread across multiple tables in a relational database.

### Q57. What are the types of JOINs?
**Answer:**
1. **INNER JOIN:** Returns rows with matching values in both tables.
2. **LEFT (OUTER) JOIN:** Returns all rows from the left table and matched rows from the right table.
3. **RIGHT (OUTER) JOIN:** Returns all rows from the right table and matched rows from the left table.
4. **FULL (OUTER) JOIN:** Returns all rows from both tables, with NULLs for unmatched rows.
5. **CROSS JOIN:** Returns the Cartesian product of both tables.
6. **SELF JOIN:** A table joined with itself.

### Q58. What is an INNER JOIN?
**Answer:** An INNER JOIN returns only the rows that have matching values in both tables being joined. It is the most common type of join. Example:
```sql
SELECT employees.name, departments.dept_name
FROM employees
INNER JOIN departments ON employees.dept_id = departments.dept_id;
```

### Q59. What is a LEFT JOIN?
**Answer:** A LEFT JOIN (LEFT OUTER JOIN) returns all rows from the left table and the matched rows from the right table. If there is no match, NULL values are returned for the right table's columns.

### Q60. What is a RIGHT JOIN?
**Answer:** A RIGHT JOIN (RIGHT OUTER JOIN) returns all rows from the right table and the matched rows from the left table. If there is no match, NULL values are returned for the left table's columns.

### Q61. What is a FULL OUTER JOIN?
**Answer:** A FULL OUTER JOIN returns all rows from both tables. Where there is a match, the combined row is returned; where there is no match, NULLs are used for the missing side.

### Q62. What is a CROSS JOIN?
**Answer:** A CROSS JOIN returns the Cartesian product of the two tables—i.e., every row in the first table is combined with every row in the second table. If table A has m rows and table B has n rows, the result has m × n rows.

### Q63. What is a SELF JOIN?
**Answer:** A SELF JOIN is a join in which a table is joined with itself. It is useful for comparing rows within the same table, such as finding employees and their managers in an employee table. The table must be referenced with aliases.

### Q64. What is a NATURAL JOIN?
**Answer:** A NATURAL JOIN joins two tables based on columns with the same name and data type. It automatically matches such columns without specifying an ON clause. Duplicate columns are eliminated from the result.

### Q65. What is the difference between INNER JOIN and OUTER JOIN?
**Answer:**
- **INNER JOIN:** Returns only matching rows from both tables; non-matching rows are excluded.
- **OUTER JOIN:** Returns matching rows plus non-matching rows from one or both tables (LEFT, RIGHT, or FULL), with NULLs for missing matches.

---

## 7. Indexes & Performance

### Q66. What is an index?
**Answer:** An index is a database structure that improves the speed of data retrieval operations on a table. It works like a book's index, allowing the database to find data without scanning every row. Indexes are created on one or more columns.

### Q67. What are the types of indexes?
**Answer:**
1. **Clustered Index:** Determines the physical order of data in the table. Only one per table.
2. **Non-Clustered Index:** Separate structure with pointers to data. Multiple per table.
3. **Unique Index:** Ensures all values in the indexed column are unique.
4. **Composite Index:** Index on multiple columns.
5. **Bitmap Index:** Uses bitmaps, efficient for low-cardinality columns.

### Q68. What are the advantages and disadvantages of indexes?
**Answer:**
**Advantages:**
- Faster data retrieval.
- Efficient sorting and grouping.
- Enforcement of uniqueness constraints.

**Disadvantages:**
- Additional storage space.
- Slower INSERT, UPDATE, DELETE (index must be maintained).
- Overhead on frequently updated tables.

### Q69. What is query optimization?
**Answer:** Query optimization is the process of selecting the most efficient execution plan for a query. The DBMS query optimizer evaluates multiple strategies (e.g., join order, index usage) and chooses the one with the lowest estimated cost.

### Q70. What is an execution plan?
**Answer:** An execution plan is a detailed roadmap that the database query optimizer generates to execute a SQL statement. It shows the operations (scans, joins, sorts), the order, and the estimated cost. Tools like `EXPLAIN` or `EXPLAIN ANALYZE` display execution plans.

### Q71. How can you optimize a slow query?
**Answer:**
1. Use indexes on columns used in WHERE, JOIN, and ORDER BY clauses.
2. Avoid `SELECT *`; fetch only needed columns.
3. Use appropriate JOIN types.
4. Avoid nested subqueries; use JOINs where possible.
5. Limit the result set with WHERE and LIMIT.
6. Analyze the execution plan to identify bottlenecks.
7. Normalize or denormalize as needed.

### Q72. What is a covering index?
**Answer:** A covering index is an index that contains all the columns needed to satisfy a query. When a query can be fully satisfied by the index alone (without accessing the table data), it is called a "covering" query, which is very fast.

### Q73. What is the difference between a heap table and a clustered table?
**Answer:**
- **Heap Table:** Data is stored in no particular order (unordered). New rows are appended.
- **Clustered Table:** Data is stored in the order defined by the clustered index, enabling faster range queries and ordered access.

---

## 8. Transactions & Concurrency

### Q74. What is a transaction?
**Answer:** A transaction is a logical unit of work consisting of one or more database operations (INSERT, UPDATE, DELETE). It must be executed as a whole—either all operations succeed, or none do. Transactions ensure data consistency and integrity.

### Q75. What are ACID properties?
**Answer:**
- **Atomicity:** A transaction is all-or-nothing—either all operations complete or none do.
- **Consistency:** A transaction takes the database from one valid state to another, maintaining integrity constraints.
- **Isolation:** Concurrent transactions do not interfere with each other; each transaction appears to execute in isolation.
- **Durability:** Once a transaction is committed, its changes are permanent, even in case of system failure.

### Q76. What is concurrency control?
**Answer:** Concurrency control is the process of managing simultaneous access to the database to ensure data consistency when multiple transactions execute concurrently. Techniques include locking, timestamp ordering, and multi-version concurrency control (MVCC).

### Q77. What is a lock in DBMS?
**Answer:** A lock is a mechanism used to control concurrent access to data. When a transaction locks a data item, it prevents other transactions from modifying (or even reading, depending on lock type) that item until the lock is released.

### Q78. What are the types of locks?
**Answer:**
1. **Shared Lock (S-lock / Read Lock):** Multiple transactions can read the data simultaneously, but none can modify it.
2. **Exclusive Lock (X-lock / Write Lock):** Only one transaction can access the data; no other transaction can read or write it.
3. **Update Lock:** Used when a transaction intends to update data, preventing deadlocks.
4. **Intent Lock:** Indicates that a transaction intends to acquire locks at a lower granularity level.

### Q79. What is a deadlock?
**Answer:** A deadlock occurs when two or more transactions are waiting for each other to release locks, creating a cycle of dependency. None of the transactions can proceed, and the DBMS must detect and resolve the deadlock by rolling back one of the transactions.

### Q80. How can deadlocks be prevented?
**Answer:**
1. **Lock ordering:** Ensure all transactions acquire locks in a predefined order.
2. **Lock timeout:** Set a maximum time a transaction waits for a lock; abort on timeout.
3. **Wait-die scheme:** Older transactions wait; newer ones are aborted.
4. **Wound-wait scheme:** Older transactions preempt (wound) newer ones; newer ones wait.
5. **Two-phase locking protocol:** Follow strict protocols to avoid deadlocks.

### Q81. What is two-phase locking (2PL)?
**Answer:** Two-phase locking is a concurrency control protocol that ensures conflict-serializable schedules. It has two phases:
1. **Growing phase:** Transaction acquires locks but does not release any.
2. **Shrinking phase:** Transaction releases locks but does not acquire any new ones.

### Q82. What is a schedule in DBMS?
**Answer:** A schedule (or history) is the order in which operations from multiple transactions are executed. It defines the sequence of read, write, commit, and abort operations across concurrent transactions.

### Q83. What is a serial schedule?
**Answer:** A serial schedule is one in which transactions are executed one after another, with no interleaving. Each transaction completes before the next begins. Serial schedules guarantee consistency but offer poor concurrency.

### Q84. What is a serializable schedule?
**Answer:** A serializable schedule is a non-serial schedule whose outcome is equivalent to some serial schedule. It provides the correctness of serial execution while allowing concurrent operations, improving performance.

### Q85. What are the types of serializability?
**Answer:**
1. **Conflict Serializability:** A schedule is conflict-serializable if it can be transformed into a serial schedule by swapping non-conflicting operations.
2. **View Serializability:** A schedule is view-serializable if it is view-equivalent to a serial schedule. It is less strict than conflict serializability.

### Q86. What is an isolation level?
**Answer:** An isolation level defines the degree to which a transaction is isolated from other concurrent transactions. SQL standard levels:
1. **Read Uncommitted:** Can read uncommitted (dirty) data.
2. **Read Committed:** Can only read committed data.
3. **Repeatable Read:** Same query returns same results within a transaction.
4. **Serializable:** Full isolation; transactions appear to execute serially.

### Q87. What are dirty reads, non-repeatable reads, and phantom reads?
**Answer:**
- **Dirty Read:** A transaction reads uncommitted data from another transaction that may later be rolled back.
- **Non-Repeatable Read:** A transaction reads the same row twice and gets different values because another transaction modified it in between.
- **Phantom Read:** A transaction re-executes a query and finds new rows inserted by another transaction.

### Q88. What is MVCC (Multi-Version Concurrency Control)?
**Answer:** MVCC is a concurrency control method where each transaction sees a snapshot of the database at a point in time. Multiple versions of data are maintained, allowing readers to not block writers and vice versa. Used by PostgreSQL, Oracle, and others.

---

## 9. Advanced Concepts

### Q89. What is a trigger?
**Answer:** A trigger is a special type of stored procedure that automatically executes (fires) in response to certain events on a table, such as INSERT, UPDATE, or DELETE. Triggers are used for auditing, enforcing business rules, and maintaining data integrity.

### Q90. What is a stored procedure?
**Answer:** A stored procedure is a precompiled, named set of SQL statements stored in the database. It can accept input parameters, perform operations, and return results. Stored procedures improve performance, security, and code reusability.

### Q91. What is the difference between a trigger and a stored procedure?
**Answer:**
| Trigger | Stored Procedure |
|---------|-----------------|
| Automatically fires on events | Explicitly called by user/application |
| Cannot accept parameters | Can accept parameters |
| Cannot return values directly | Can return values |
| Used for auditing/integrity | Used for complex business logic |
| Attached to a table | Standalone database object |

### Q92. What is a cursor?
**Answer:** A cursor is a database object used to retrieve and manipulate individual rows from a result set one at a time. It is useful when you need to process rows sequentially. Types: implicit (auto-created by DBMS) and explicit (defined by programmer).

### Q93. What is the difference between a function and a stored procedure?
**Answer:**
| Function | Stored Procedure |
|----------|-----------------|
| Must return a value | May or may not return a value |
| Can be used in SELECT statements | Cannot be used in SELECT statements |
| Cannot perform DML (in most DBs) | Can perform DML operations |
| Cannot have transaction control | Can have transaction control |
| Only input parameters | Input and output parameters |

### Q94. What is sharding?
**Answer:** Sharding is a database partitioning technique that distributes data across multiple machines (shards). Each shard holds a subset of the data, enabling horizontal scaling and improved performance for large datasets. Common in distributed databases like MongoDB.

### Q95. What is replication?
**Answer:** Replication is the process of copying data from a primary database to one or more secondary databases. It improves data availability, fault tolerance, and read performance. Types: synchronous, asynchronous, master-slave, and master-master replication.

### Q96. What is a NoSQL database?
**Answer:** NoSQL (Not Only SQL) databases are non-relational databases designed for flexible, scalable data storage. They do not use fixed table schemas and are optimized for specific data models:
- **Document stores:** MongoDB, CouchDB
- **Key-value stores:** Redis, DynamoDB
- **Column-family stores:** Cassandra, HBase
- **Graph databases:** Neo4j, ArangoDB

### Q97. What is the difference between SQL and NoSQL?
**Answer:**
| SQL (RDBMS) | NoSQL |
|-------------|-------|
| Relational, table-based | Non-relational, various models |
| Fixed schema | Flexible/dynamic schema |
| Vertically scalable | Horizontally scalable |
| ACID compliant | Often BASE (eventual consistency) |
| Examples: MySQL, PostgreSQL | Examples: MongoDB, Cassandra |
| Good for complex queries | Good for large, unstructured data |

### Q98. What is a data warehouse?
**Answer:** A data warehouse is a centralized repository that stores integrated, historical data from multiple sources. It is designed for analytical processing (OLAP) and supports business intelligence, reporting, and data mining. Unlike OLTP databases, it is optimized for read-heavy analytical queries.

### Q99. What is OLTP vs OLAP?
**Answer:**
| OLTP | OLAP |
|------|------|
| Online Transaction Processing | Online Analytical Processing |
| Handles day-to-day transactions | Handles complex analytical queries |
| Many short, fast transactions | Fewer, complex queries on large data |
| Current, operational data | Historical, aggregated data |
| Normalized schema | Denormalized (star/snowflake schema) |
| Examples: banking, e-commerce | Examples: reporting, BI dashboards |

### Q100. What is CAP theorem?
**Answer:** The CAP theorem states that a distributed database system can provide at most two of the three guarantees simultaneously:
- **Consistency:** All nodes see the same data at the same time.
- **Availability:** Every request receives a response (without guarantee it's the latest).
- **Partition Tolerance:** The system continues to operate despite network partitions.

In case of a network partition, the system must choose between Consistency and Availability. This is fundamental to designing distributed databases.

---

## 📌 Quick Revision Tips

- Master **SQL basics** (SELECT, JOIN, GROUP BY, subqueries) — these are almost always asked.
- Understand **normalization (1NF to BCNF)** with examples.
- Know the **ACID properties** and concurrency issues (deadlocks, isolation levels).
- Practice writing queries for common scenarios (second highest salary, duplicate records, etc.).
- Be familiar with **indexes and query optimization** for performance-focused roles.
- For advanced roles, study **sharding, replication, CAP theorem, and NoSQL**.

---

> **Note:** This document covers the top 100 DBMS interview questions. For hands-on practice, set up a local database (MySQL or PostgreSQL) and try writing queries for each concept discussed above.

---

*Compiled with 💙 for aspiring database professionals.*

# 📚 Top 100 Computer Networks Interview Questions & Answers

> A comprehensive collection of the most frequently asked Computer Networks (CN) interview questions with detailed answers.

---

## Table of Contents

1. [Networking Basics](#1-networking-basics)
2. [OSI & TCP/IP Models](#2-osi--tcpip-models)
3. [Physical & Data Link Layer](#3-physical--data-link-layer)
4. [Network Layer](#4-network-layer)
5. [Transport Layer](#5-transport-layer)
6. [Application Layer](#6-application-layer)
7. [Protocols & Services](#7-protocols--services)
8. [Network Security](#8-network-security)
9. [Network Devices & Topologies](#9-network-devices--topologies)
10. [Advanced Networking Concepts](#10-advanced-networking-concepts)

---

## 1. Networking Basics

### Q1. What is a computer network?
**Answer:** A computer network is a collection of interconnected devices (computers, servers, routers, etc.) that communicate with each other to share resources, data, and services. Networks can range from small local connections to global systems like the Internet.

### Q2. What are the types of networks?
**Answer:**
1. **PAN (Personal Area Network):** Covers a very small area, e.g., Bluetooth connections (up to ~10 meters).
2. **LAN (Local Area Network):** Covers a small geographical area, e.g., office, building (up to ~1 km).
3. **MAN (Metropolitan Area Network):** Covers a city or large campus (up to ~50 km).
4. **WAN (Wide Area Network):** Covers large geographical areas, e.g., the Internet (spanning countries/continents).
5. **GAN (Global Area Network):** Global-scale network connecting multiple WANs.

### Q3. What are the advantages of computer networks?
**Answer:**
- **Resource sharing:** Share printers, storage, and software.
- **Communication:** Email, messaging, video calls.
- **Data sharing:** Centralized data access.
- **Reliability:** Backup and redundancy.
- **Cost efficiency:** Shared resources reduce individual costs.
- **Scalability:** Easy to add new devices.

### Q4. What is a node and a link?
**Answer:**
- **Node:** A device (computer, router, switch) connected to a network that can send, receive, or forward information.
- **Link:** The physical or logical connection between two nodes, which can be wired (cable, fiber) or wireless (Wi-Fi, satellite).

### Q5. What is bandwidth?
**Answer:** Bandwidth is the maximum data transfer rate of a network connection, measured in bits per second (bps), Kbps, Mbps, or Gbps. It represents the capacity of the communication channel—higher bandwidth means more data can be transmitted in a given time.

### Q6. What is latency?
**Answer:** Latency is the time delay between the initiation of a data transfer and the moment the data arrives at its destination. It is measured in milliseconds (ms) and includes propagation delay, transmission delay, processing delay, and queuing delay.

### Q7. What is the difference between bandwidth and throughput?
**Answer:**
| Bandwidth | Throughput |
|-----------|-----------|
| Maximum possible data transfer rate | Actual data transfer rate achieved |
| Theoretical capacity | Measured performance |
| Fixed for a given connection | Varies based on network conditions |
| Higher value | Always ≤ bandwidth |

### Q8. What is a protocol?
**Answer:** A protocol is a set of rules and conventions that govern how data is transmitted and received over a network. It defines the format, timing, sequencing, and error control for communication between devices. Examples: TCP, IP, HTTP, FTP.

### Q9. What is the difference between simplex, half-duplex, and full-duplex?
**Answer:**
- **Simplex:** Communication is unidirectional—only one device transmits, the other receives (e.g., TV broadcasting).
- **Half-Duplex:** Both devices can transmit and receive, but not simultaneously—only one direction at a time (e.g., walkie-talkie).
- **Full-Duplex:** Both devices can transmit and receive simultaneously (e.g., telephone, modern Ethernet).

### Q10. What is unicast, multicast, and broadcast?
**Answer:**
- **Unicast:** One-to-one communication—data sent from one sender to one specific receiver.
- **Multicast:** One-to-many communication—data sent from one sender to a group of interested receivers.
- **Broadcast:** One-to-all communication—data sent from one sender to all devices on the network.

---

## 2. OSI & TCP/IP Models

### Q11. What is the OSI model?
**Answer:** The OSI (Open Systems Interconnection) model is a 7-layer conceptual framework that standardizes network communication. From bottom to top, the layers are: Physical, Data Link, Network, Transport, Session, Presentation, and Application. Each layer has specific functions and interacts with the layers above and below it.

### Q12. What are the 7 layers of the OSI model?
**Answer:**
1. **Physical Layer (Layer 1):** Transmits raw bits over a physical medium. Handles cables, signals, voltages.
2. **Data Link Layer (Layer 2):** Provides node-to-node data transfer, error detection, and MAC addressing.
3. **Network Layer (Layer 3):** Handles routing and logical addressing (IP addresses).
4. **Transport Layer (Layer 4):** Provides end-to-end communication, reliability, and flow control (TCP, UDP).
5. **Session Layer (Layer 5):** Manages sessions, synchronization, and dialog control.
6. **Presentation Layer (Layer 6):** Handles data translation, encryption, and compression.
7. **Application Layer (Layer 7):** Provides network services to user applications (HTTP, FTP, SMTP).

### Q13. What is the TCP/IP model?
**Answer:** The TCP/IP model is a 4-layer networking model used as the foundation of the Internet. The layers are:
1. **Link/Network Access Layer** (combines OSI Physical + Data Link)
2. **Internet Layer** (OSI Network)
3. **Transport Layer** (OSI Transport)
4. **Application Layer** (combines OSI Session + Presentation + Application)

### Q14. What is the difference between OSI and TCP/IP models?
**Answer:**
| OSI Model | TCP/IP Model |
|-----------|-------------|
| 7 layers | 4 layers |
| Developed by ISO | Developed by ARPANET/DOD |
| Conceptual/theoretical | Practical and implemented |
| Strict boundaries between layers | Flexible boundaries |
| Defines presentation & session layers separately | Merged into application layer |
| Network layer supports both connection-oriented & connectionless | Network layer is connectionless (IP) |

### Q15. Which protocols work at each layer of the OSI model?
**Answer:**
| Layer | Protocols |
|-------|-----------|
| Application | HTTP, FTP, SMTP, DNS, SNMP, Telnet |
| Presentation | SSL/TLS, JPEG, ASCII, MPEG |
| Session | NetBIOS, RPC, PPTP |
| Transport | TCP, UDP, SCTP |
| Network | IP, ICMP, ARP, OSPF, BGP |
| Data Link | Ethernet, PPP, HDLC, Frame Relay |
| Physical | Ethernet physical, RS-232, DSL, 802.11 |

### Q16. What is encapsulation in networking?
**Answer:** Encapsulation is the process of adding headers (and sometimes trailers) to data as it passes down the OSI/TCP-IP layers. Each layer adds its own control information. For example, the transport layer adds a TCP header, the network layer adds an IP header, and the data link layer adds a frame header and trailer.

### Q17. What is the PDU (Protocol Data Unit) at each layer?
**Answer:**
| Layer | PDU |
|-------|-----|
| Application, Presentation, Session | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

### Q18. What is the difference between connection-oriented and connectionless communication?
**Answer:**
| Connection-Oriented | Connectionless |
|---------------------|---------------|
| Establishes connection before data transfer | No connection setup needed |
| Reliable, guarantees delivery | Unreliable, no delivery guarantee |
| Example: TCP | Example: UDP, IP |
| Uses acknowledgments | No acknowledgments |
| Slower due to overhead | Faster |

---

## 3. Physical & Data Link Layer

### Q19. What is the physical layer responsible for?
**Answer:** The physical layer is responsible for transmitting raw bits over a physical communication medium. It defines hardware specifications (cables, connectors), encoding/signaling, data rate, transmission mode (simplex, half-duplex, full-duplex), and the physical topology of the network.

### Q20. What are the types of transmission media?
**Answer:**
1. **Guided (Wired):** Twisted pair cable, Coaxial cable, Fiber optic cable.
2. **Unguided (Wireless):** Radio waves, Microwaves, Infrared, Satellite.

### Q21. What is twisted pair cable?
**Answer:** Twisted pair cable consists of two copper wires twisted around each other to reduce electromagnetic interference (EMI) and crosstalk. Types:
- **UTP (Unshielded Twisted Pair):** No additional shielding; commonly used in Ethernet.
- **STP (Shielded Twisted Pair):** Has a metallic shield for extra protection against interference.

### Q22. What is the difference between baseband and broadband?
**Answer:**
- **Baseband:** Transmits digital signals using the entire bandwidth of the medium. One signal at a time. Used in Ethernet.
- **Broadband:** Transmits analog signals, dividing bandwidth into multiple channels. Multiple signals simultaneously. Used in cable TV and DSL.

### Q23. What is the data link layer responsible for?
**Answer:** The data link layer provides reliable node-to-node data transfer. Its key functions include:
- Framing (dividing data into frames).
- Physical addressing (MAC addresses).
- Error detection and correction.
- Flow control.
- Media access control (MAC).

### Q24. What is MAC address?
**Answer:** A MAC (Media Access Control) address is a 48-bit (6-byte) hardware address uniquely identifying a network interface card (NIC). It is typically represented in hexadecimal (e.g., `00:1A:2B:3C:4D:5E`). MAC addresses operate at the Data Link layer and are assigned by the manufacturer.

### Q25. What is the difference between MAC address and IP address?
**Answer:**
| MAC Address | IP Address |
|-------------|-----------|
| 48-bit hardware address | 32-bit (IPv4) or 128-bit (IPv6) logical address |
| Assigned by manufacturer | Assigned by network/ISP |
| Physical, permanent | Logical, can change |
| Operates at Data Link Layer | Operates at Network Layer |
| Example: 00:1A:2B:3C:4D:5E | Example: 192.168.1.1 |

### Q26. What is framing?
**Answer:** Framing is the process of dividing the stream of bits from the network layer into manageable units called frames. The data link layer adds a header (containing source and destination MAC addresses) and a trailer (containing error-checking data) to each frame.

### Q27. What is error detection? What techniques are used?
**Answer:** Error detection is the process of identifying errors introduced during data transmission. Common techniques:
1. **Parity Check:** Adds a parity bit to make the number of 1s even or odd. Simple but limited.
2. **Checksum:** Sums all data bytes and sends the result; receiver verifies.
3. **CRC (Cyclic Redundancy Check):** Uses polynomial division to detect errors. Most robust and widely used.

### Q28. What is CSMA/CD?
**Answer:** CSMA/CD (Carrier Sense Multiple Access with Collision Detection) is a network protocol used in Ethernet networks to detect and manage collisions. A device listens to the medium (carrier sense) before transmitting. If a collision is detected, all transmitting devices stop, wait for a random backoff time, and retry.

### Q29. What is CSMA/CA?
**Answer:** CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance) is used in wireless networks (Wi-Fi). Unlike CSMA/CD, it tries to avoid collisions by having devices wait for a clear channel and send a request-to-send (RTS) / clear-to-send (CTS) handshake before transmitting data.

### Q30. What is the difference between CSMA/CD and CSMA/CA?
**Answer:**
| CSMA/CD | CSMA/CA |
|---------|---------|
| Detects collisions | Avoids collisions |
| Used in wired Ethernet | Used in wireless (Wi-Fi) |
| Retransmits after collision | Waits before transmitting |
| More efficient after collision | More overhead due to RTS/CTS |

### Q31. What is a VLAN?
**Answer:** A VLAN (Virtual Local Area Network) is a logical grouping of network devices that appear to be on the same LAN despite their physical location. VLANs are created using switches and help improve security, reduce broadcast traffic, and simplify network management.

### Q32. What is ARP?
**Answer:** ARP (Address Resolution Protocol) is used to map an IP address to a MAC address. When a device needs to communicate with another on the same local network, it sends an ARP broadcast request asking, "Who has this IP address?" The device with that IP responds with its MAC address.

### Q33. What is RARP?
**Answer:** RARP (Reverse Address Resolution Protocol) does the opposite of ARP—it maps a MAC address to an IP address. A diskless workstation uses RARP to discover its IP address from a RARP server. It has largely been replaced by BOOTP and DHCP.

---

## 4. Network Layer

### Q34. What is the network layer responsible for?
**Answer:** The network layer is responsible for routing packets from source to destination across multiple networks. It handles logical addressing (IP addresses), routing (determining the best path), packet forwarding, and fragmentation/reassembly. Key protocols: IP, ICMP, OSPF, BGP.

### Q35. What is an IP address?
**Answer:** An IP (Internet Protocol) address is a unique logical address assigned to each device on a network. It identifies the device and its location on the network. IPv4 addresses are 32-bit (e.g., `192.168.1.1`), and IPv6 addresses are 128-bit (e.g., `2001:0db8:85a3::8a2e:0370:7334`).

### Q36. What are the classes of IP addresses?
**Answer:**
| Class | Range | Default Subnet Mask | # Networks | # Hosts/Network |
|-------|-------|---------------------|-----------|-----------------|
| A | 1.0.0.0 – 126.255.255.255 | 255.0.0.0 | 126 | 16,777,214 |
| B | 128.0.0.0 – 191.255.255.255 | 255.255.0.0 | 16,384 | 65,534 |
| C | 192.0.0.0 – 223.255.255.255 | 255.255.255.0 | 2,097,152 | 254 |
| D | 224.0.0.0 – 239.255.255.255 | N/A (multicast) | — | — |
| E | 240.0.0.0 – 255.255.255.255 | Reserved | — | — |

### Q37. What is the difference between IPv4 and IPv6?
**Answer:**
| IPv4 | IPv6 |
|------|------|
| 32-bit address | 128-bit address |
| ~4.3 billion addresses | ~340 undecillion addresses |
| Decimal notation (e.g., 192.168.1.1) | Hexadecimal notation (e.g., 2001:db8::1) |
| Uses DHCP for configuration | Supports auto-configuration (SLAAC) |
| Header size: 20-60 bytes | Header size: 40 bytes (fixed) |
| No built-in security | Built-in IPsec support |

### Q38. What is a subnet mask?
**Answer:** A subnet mask is a 32-bit number that divides an IP address into network and host portions. It determines which part of the IP address represents the network and which part represents the host. For example, `255.255.255.0` means the first 24 bits are the network portion and the last 8 bits are the host portion.

### Q39. What is subnetting?
**Answer:** Subnetting is the process of dividing a large network into smaller, more manageable sub-networks (subnets). It improves network performance, security, and address utilization. It borrows bits from the host portion to create additional network segments.

### Q40. What is CIDR?
**Answer:** CIDR (Classless Inter-Domain Routing) is a method for allocating IP addresses and routing that replaces the traditional class-based system. It uses a suffix notation (e.g., `192.168.1.0/24`) to indicate the number of network bits, allowing for more flexible and efficient address allocation.

### Q41. What is NAT?
**Answer:** NAT (Network Address Translation) is a technique that allows multiple devices on a private network to share a single public IP address for accessing the Internet. It translates private IP addresses to public ones, conserving IPv4 address space and providing a level of security by hiding internal addresses.

### Q42. What is the difference between public and private IP addresses?
**Answer:**
- **Public IP Address:** Unique across the Internet, assigned by ISPs, routable on the Internet.
- **Private IP Address:** Used within a private network, not routable on the Internet. Ranges:
  - Class A: `10.0.0.0 – 10.255.255.255`
  - Class B: `172.16.0.0 – 172.31.255.255`
  - Class C: `192.168.0.0 – 192.168.255.255`

### Q43. What is ICMP?
**Answer:** ICMP (Internet Control Message Protocol) is a network layer protocol used for sending error messages and operational information. It is used by `ping` and `traceroute` utilities. Common ICMP messages include: Echo Request/Reply, Destination Unreachable, Time Exceeded, and Redirect.

### Q44. What is routing?
**Answer:** Routing is the process of selecting the best path for data packets to travel from source to destination across networks. Routers use routing tables and algorithms to determine the optimal path. Types of routing: static (manually configured) and dynamic (learned via routing protocols).

### Q45. What is the difference between static and dynamic routing?
**Answer:**
| Static Routing | Dynamic Routing |
|---------------|----------------|
| Routes configured manually | Routes learned via protocols |
| No routing protocol overhead | Uses routing protocols (OSPF, RIP, BGP) |
| Suitable for small networks | Suitable for large networks |
| Does not adapt to topology changes | Automatically adapts to changes |
| More secure (no routing updates) | Less secure (routing updates exchanged) |

### Q46. What are the types of routing algorithms?
**Answer:**
1. **Distance Vector:** Each router shares its entire routing table with neighbors (e.g., RIP). Uses hop count.
2. **Link State:** Each router shares link state info with all routers; builds a complete topology map (e.g., OSPF). Uses Dijkstra's algorithm.
3. **Path Vector:** Records the path (AS path) to destinations (e.g., BGP).

### Q47. What is RIP?
**Answer:** RIP (Routing Information Protocol) is a distance vector routing protocol that uses hop count as its metric. The maximum hop count is 15 (16 = unreachable). It broadcasts its routing table every 30 seconds. RIP is simple but slow to converge and limited to small networks.

### Q48. What is OSPF?
**Answer:** OSPF (Open Shortest Path First) is a link-state routing protocol that uses Dijkstra's Shortest Path First algorithm to find the best path. It supports hierarchical routing using areas, converges quickly, and is suitable for large networks. It uses cost (based on bandwidth) as its metric.

### Q49. What is BGP?
**Answer:** BGP (Border Gateway Protocol) is a path vector routing protocol used to exchange routing information between autonomous systems (AS) on the Internet. It is the protocol that makes the Internet work by determining the best path for data to travel between different networks/ISPs.

### Q50. What is packet switching?
**Answer:** Packet switching is a method of data transmission where data is broken into small packets, each routed independently through the network. Packets may take different paths and are reassembled at the destination. It is more efficient than circuit switching for bursty data and is used by the Internet.

### Q51. What is the difference between packet switching and circuit switching?
**Answer:**
| Circuit Switching | Packet Switching |
|-------------------|-----------------|
| Dedicated path established before transfer | No dedicated path; packets routed independently |
| Resources reserved for entire connection | Resources shared (on-demand) |
| Constant data rate | Variable data rate |
| Example: Telephone network | Example: Internet |
| Less efficient for bursty data | More efficient for bursty data |

### Q52. What is TTL (Time to Live)?
**Answer:** TTL is a field in the IP packet header that limits the lifespan of a packet. Each router that forwards the packet decrements the TTL by 1. When TTL reaches 0, the packet is discarded (and an ICMP Time Exceeded message is sent). This prevents packets from circulating indefinitely.

---

## 5. Transport Layer

### Q53. What is the transport layer responsible for?
**Answer:** The transport layer provides end-to-end communication between processes on different hosts. It handles:
- Segmentation and reassembly of data.
- Port addressing (identifying processes using port numbers).
- Connection control (connection-oriented or connectionless).
- Flow control, error control, and congestion control.

### Q54. What is TCP?
**Answer:** TCP (Transmission Control Protocol) is a connection-oriented, reliable transport layer protocol. It establishes a connection using a three-way handshake, guarantees ordered and error-free delivery of data, and provides flow and congestion control. Used by HTTP, FTP, SMTP, etc.

### Q55. What is UDP?
**Answer:** UDP (User Datagram Protocol) is a connectionless, unreliable transport layer protocol. It sends datagrams without establishing a connection, provides no guarantee of delivery, ordering, or error recovery, but is fast and lightweight. Used by DNS, DHCP, video streaming, VoIP, etc.

### Q56. What is the difference between TCP and UDP?
**Answer:**
| TCP | UDP |
|-----|-----|
| Connection-oriented | Connectionless |
| Reliable (guaranteed delivery) | Unreliable (no delivery guarantee) |
| Ordered delivery | No ordering guarantee |
| Uses 3-way handshake | No handshake |
| Slower due to overhead | Faster |
| Flow & congestion control | No flow/congestion control |
| 20-byte header | 8-byte header |
| Examples: HTTP, FTP, SMTP | Examples: DNS, DHCP, TFTP |

### Q57. What is the TCP three-way handshake?
**Answer:** The three-way handshake establishes a TCP connection:
1. **SYN:** Client sends a SYN (synchronize) packet with a sequence number to the server.
2. **SYN-ACK:** Server responds with a SYN-ACK packet, acknowledging the client's SYN and sending its own sequence number.
3. **ACK:** Client sends an ACK packet acknowledging the server's SYN. The connection is now established.

### Q58. What is the TCP four-way handshake (connection termination)?
**Answer:** TCP connection termination (also called FIN handshake):
1. **FIN:** The initiating side sends a FIN packet.
2. **ACK:** The receiving side acknowledges the FIN.
3. **FIN:** The receiving side sends its own FIN.
4. **ACK:** The initiating side acknowledges the FIN. The connection is closed.

### Q59. What are TCP sequence numbers used for?
**Answer:** TCP sequence numbers are used to identify and order segments of data. Each byte of data is assigned a sequence number. This ensures that:
- Segments are reassembled in the correct order.
- Lost segments can be detected and retransmitted.
- Duplicate segments can be identified and discarded.

### Q60. What is flow control in TCP?
**Answer:** Flow control prevents a fast sender from overwhelming a slow receiver. TCP uses a sliding window mechanism where the receiver advertises its available buffer space (window size) in the ACK packets. The sender adjusts its sending rate based on this window size.

### Q61. What is congestion control in TCP?
**Answer:** Congestion control prevents network congestion by adjusting the sending rate based on network conditions. TCP congestion control phases:
1. **Slow Start:** Window size starts at 1 and doubles each RTT.
2. **Congestion Avoidance:** After a threshold (ssthresh), window grows linearly.
3. **Fast Retransmit:** On 3 duplicate ACKs, retransmit without waiting for timeout.
4. **Fast Recovery:** Reduces window and continues.

### Q62. What is a port number?
**Answer:** A port number is a 16-bit identifier (0–65535) used to identify a specific process or service on a device. Combined with an IP address, it forms a socket that uniquely identifies a communication endpoint. Well-known ports (0–1023) are reserved for standard services.

### Q63. What are well-known port numbers?
**Answer:**
| Protocol | Port |
|----------|------|
| HTTP | 80 |
| HTTPS | 443 |
| FTP | 21 |
| SSH | 22 |
| Telnet | 23 |
| SMTP | 25 |
| DNS | 53 |
| DHCP | 67/68 |
| POP3 | 110 |
| IMAP | 143 |
| SNMP | 161 |

### Q64. What is a socket?
**Answer:** A socket is one endpoint of a two-way communication link between two programs running on a network. It is defined by the combination of an IP address and a port number. Sockets enable inter-process communication over a network.

### Q65. What is the sliding window protocol?
**Answer:** The sliding window protocol is a flow control mechanism that allows multiple packets to be sent before waiting for an acknowledgment. The "window" represents the maximum number of unacknowledged packets the sender can transmit. As ACKs are received, the window "slides" forward.

### Q66. What is the difference between Go-Back-N and Selective Repeat?
**Answer:**
| Go-Back-N | Selective Repeat |
|-----------|-----------------|
| Sender retransmits all packets from the lost one onward | Sender retransmits only the lost packet |
| Receiver discards out-of-order packets | Receiver buffers out-of-order packets |
| Simpler, less buffer needed | More complex, more buffer needed |
| Lower efficiency (more retransmissions) | Higher efficiency |

---

## 6. Application Layer

### Q67. What is the application layer responsible for?
**Answer:** The application layer is the topmost layer of the OSI model. It provides network services directly to end-user applications. It handles high-level protocols, data formatting, and user interaction. Protocols include HTTP, FTP, SMTP, DNS, DHCP, SNMP, and Telnet.

### Q68. What is HTTP?
**Answer:** HTTP (HyperText Transfer Protocol) is an application layer protocol used for transmitting web pages and other web content. It operates on a request-response model between a client (browser) and server. HTTP is stateless (each request is independent) and uses TCP port 80. HTTPS is the secure version using SSL/TLS on port 443.

### Q69. What is the difference between HTTP and HTTPS?
**Answer:**
| HTTP | HTTPS |
|------|-------|
| Not encrypted | Encrypted using SSL/TLS |
| Port 80 | Port 443 |
| No certificates needed | Requires SSL certificate |
| Faster (no encryption overhead) | Slightly slower due to encryption |
| Less secure | More secure |
| URL starts with `http://` | URL starts with `https://` |

### Q70. What are HTTP methods?
**Answer:**
- **GET:** Retrieves data from the server.
- **POST:** Sends data to the server (e.g., form submission).
- **PUT:** Updates or creates a resource.
- **DELETE:** Removes a resource.
- **HEAD:** Same as GET but returns only headers.
- **PATCH:** Partially modifies a resource.
- **OPTIONS:** Describes communication options.

### Q71. What is DNS?
**Answer:** DNS (Domain Name System) is a hierarchical, distributed naming system that translates human-readable domain names (e.g., `www.example.com`) into IP addresses (e.g., `93.184.216.34`). It operates on UDP port 53. DNS uses a tree-like hierarchy: Root → TLD → Second-level domain → Subdomains.

### Q72. What are the types of DNS records?
**Answer:**
- **A Record:** Maps domain to IPv4 address.
- **AAAA Record:** Maps domain to IPv6 address.
- **CNAME:** Canonical name—aliases one domain to another.
- **MX:** Mail Exchange—mail server for the domain.
- **TXT:** Text records for verification, SPF, DKIM.
- **NS:** Name Server—delegates a zone.
- **PTR:** Reverse DNS lookup (IP to domain).
- **SOA:** Start of Authority—zone information.

### Q73. What is DHCP?
**Answer:** DHCP (Dynamic Host Configuration Protocol) is a network management protocol that automatically assigns IP addresses, subnet masks, gateways, and DNS server information to devices on a network. It uses a DORA process: Discover, Offer, Request, Acknowledge. It operates on UDP ports 67 (server) and 68 (client).

### Q74. What is FTP?
**Answer:** FTP (File Transfer Protocol) is an application layer protocol used to transfer files between a client and server. It uses two connections: control connection (port 21) for commands and data connection (port 20, active mode) for file transfer. FTP can operate in active or passive mode.

### Q75. What is SMTP?
**Answer:** SMTP (Simple Mail Transfer Protocol) is a protocol used to send and route emails between mail servers. It operates on TCP port 25 (or 587 for submission). SMTP is a push protocol (used for sending); POP3 and IMAP are used for retrieving emails.

### Q76. What is the difference between POP3 and IMAP?
**Answer:**
| POP3 | IMAP |
|------|------|
| Downloads emails to local device | Accesses emails on the server |
| Removes emails from server (by default) | Emails remain on server |
| Simple, less server storage needed | More complex, supports multiple devices |
| Port 110 | Port 143 |
| Good for single-device access | Good for multi-device access |

### Q77. What is Telnet?
**Answer:** Telnet is an application layer protocol used for remote text-based access to devices. It operates on TCP port 23. Telnet sends data (including passwords) in plain text, making it insecure. It has largely been replaced by SSH (Secure Shell).

### Q78. What is SSH?
**Answer:** SSH (Secure Shell) is a cryptographic network protocol for secure remote access and management of devices. It encrypts all traffic, providing confidentiality and integrity. It operates on TCP port 22. SSH replaces insecure protocols like Telnet, rlogin, and rsh.

### Q79. What is SNMP?
**Answer:** SNMP (Simple Network Management Protocol) is used for managing and monitoring network devices (routers, switches, servers). It operates on UDP ports 161 (agent) and 162 (trap). SNMP uses a manager-agent architecture and MIBs (Management Information Bases) to organize device data.

### Q80. What is a URL?
**Answer:** A URL (Uniform Resource Locator) is a web address that specifies the location of a resource on the Internet. Format:
```
scheme://host:port/path?query#fragment
```
Example: `https://www.example.com:443/articles?id=42#section2`
- **Scheme:** `https` (protocol)
- **Host:** `www.example.com`
- **Port:** `443`
- **Path:** `/articles`
- **Query:** `id=42`
- **Fragment:** `section2`

---

## 7. Protocols & Services

### Q81. What is the difference between TCP/IP and OSI model in terms of practical use?
**Answer:** The OSI model is primarily a theoretical reference model used for understanding and teaching networking concepts. The TCP/IP model is the practical, implemented model used by the actual Internet. While OSI has 7 layers, TCP/IP condenses them into 4 layers and is the standard for real-world networking.

### Q82. What is a proxy server?
**Answer:** A proxy server is an intermediary server that sits between a client and the Internet. It forwards client requests to the target server and returns the response. Proxies provide anonymity, caching (faster access), content filtering, and security. Types: forward proxy, reverse proxy, transparent proxy.

### Q83. What is a reverse proxy?
**Answer:** A reverse proxy sits in front of web servers and forwards client requests to the appropriate backend server. It provides load balancing, security (hiding backend servers), SSL termination, and caching. Examples: Nginx, HAProxy, Apache as reverse proxy.

### Q84. What is load balancing?
**Answer:** Load balancing is the process of distributing incoming network traffic across multiple servers to ensure no single server is overwhelmed. It improves availability, responsiveness, and reliability. Methods: Round Robin, Least Connections, IP Hash, Weighted. Devices: hardware (F5) or software (Nginx, HAProxy).

### Q85. What is a CDN?
**Answer:** A CDN (Content Delivery Network) is a distributed network of servers that delivers web content to users based on their geographic location. CDNs cache content at edge servers closer to users, reducing latency, improving load times, and reducing the load on the origin server. Examples: Cloudflare, Akamai, AWS CloudFront.

### Q86. What is VPN?
**Answer:** A VPN (Virtual Private Network) creates a secure, encrypted tunnel over a public network (like the Internet) between a device and a private network. It provides privacy, security, and the ability to access geo-restricted content. Common protocols: OpenVPN, IPSec, L2TP, WireGuard.

### Q87. What is the difference between FTP and SFTP?
**Answer:**
| FTP | SFTP |
|-----|------|
| Uses two connections (control + data) | Uses single connection |
| Not encrypted | Encrypted using SSH |
| Port 21 (control), 20 (data) | Port 22 |
| Less secure | More secure |
| Separate protocol | Runs over SSH |

### Q88. What is a socket pair?
**Answer:** A socket pair is a combination of four elements that uniquely identifies a TCP connection:
- Source IP address
- Source port number
- Destination IP address
- Destination port number
Together, these four values uniquely identify a single connection in a network.

---

## 8. Network Security

### Q89. What is symmetric encryption?
**Answer:** Symmetric encryption uses a single shared key for both encryption and decryption. The same key must be securely shared between sender and receiver. It is fast and efficient for large data. Algorithms: AES, DES, 3DES, Blowfish. Challenge: secure key distribution.

### Q90. What is asymmetric encryption?
**Answer:** Asymmetric encryption uses a pair of keys—a public key (for encryption) and a private key (for decryption). The public key can be freely shared, while the private key is kept secret. It solves the key distribution problem but is slower. Algorithms: RSA, ECC, DSA. Used in SSL/TLS, SSH, digital signatures.

### Q91. What is the difference between symmetric and asymmetric encryption?
**Answer:**
| Symmetric | Asymmetric |
|-----------|-----------|
| Single shared key | Key pair (public + private) |
| Faster | Slower |
| Key distribution is a challenge | No need to share private key |
| Example: AES, DES | Example: RSA, ECC |
| Used for bulk data encryption | Used for key exchange, signatures |

### Q92. What is SSL/TLS?
**Answer:** SSL (Secure Sockets Layer) and its successor TLS (Transport Layer Security) are cryptographic protocols that provide secure communication over a network. They encrypt data, ensure integrity, and authenticate parties using certificates. TLS uses a handshake to negotiate encryption parameters and exchange keys before secure communication begins.

### Q93. What is a firewall?
**Answer:** A firewall is a network security device or software that monitors and controls incoming and outgoing network traffic based on predetermined security rules. Types:
- **Packet-filtering:** Examines headers of packets.
- **Stateful:** Tracks connection state.
- **Application-layer (proxy):** Filters at the application layer.
- **Next-Generation (NGFW):** Combines multiple techniques with deep packet inspection.

### Q94. What is IPSec?
**Answer:** IPSec (Internet Protocol Security) is a suite of protocols that provides secure communication at the IP layer. It offers:
- **Authentication Header (AH):** Data integrity and authentication.
- **Encapsulating Security Payload (ESP):** Encryption, integrity, and authentication.
- **Modes:** Transport mode (encrypts payload only) and Tunnel mode (encrypts entire packet).

### Q95. What is a digital signature?
**Answer:** A digital signature is a cryptographic technique used to verify the authenticity and integrity of a message or document. The sender signs with their private key, and the receiver verifies with the sender's public key. It ensures non-repudiation (the sender cannot deny sending the message).

### Q96. What is a Man-in-the-Middle (MITM) attack?
**Answer:** A MITM attack occurs when an attacker intercepts and potentially alters communication between two parties who believe they are directly communicating with each other. The attacker can eavesdrop, steal credentials, or inject malicious data. Prevention: encryption (TLS/SSL), certificate pinning, VPNs.

### Q97. What is a DDoS attack?
**Answer:** A DDoS (Distributed Denial of Service) attack is a malicious attempt to disrupt the normal traffic of a targeted server, service, or network by overwhelming it with a flood of Internet traffic from multiple compromised systems (botnet). Mitigation: rate limiting, traffic filtering, CDN, scrubbing centers.

### Q98. What is port scanning?
**Answer:** Port scanning is a technique used to identify open ports and services on a network device. Attackers use it to find vulnerabilities, while administrators use it for security auditing. Common tools: Nmap. Types: TCP SYN scan, TCP connect scan, UDP scan, stealth scan.

---

## 9. Network Devices & Topologies

### Q99. What are the common network topologies?
**Answer:**
1. **Bus:** All devices connected to a single central cable (bus). Easy to set up but a cable break affects all.
2. **Star:** All devices connected to a central hub/switch. Easy to manage; if central device fails, network goes down.
3. **Ring:** Devices connected in a closed loop. Data travels in one direction. A break can affect the entire ring.
4. **Mesh:** Every device connected to every other device. Highly reliable but expensive and complex.
5. **Tree:** Hierarchical structure combining star and bus topologies.
6. **Hybrid:** Combination of two or more topologies.

### Q100. What is the difference between a hub, switch, and router?
**Answer:**
| Hub | Switch | Router |
|-----|--------|--------|
| Layer 1 (Physical) | Layer 2 (Data Link) | Layer 3 (Network) |
| Broadcasts to all ports | Forwards to specific MAC address | Forwards to specific IP address |
| No intelligence | Uses MAC address table | Uses routing table |
| Shared bandwidth | Dedicated bandwidth per port | Connects different networks |
| Half-duplex | Full-duplex | Full-duplex |
| Cheap | More expensive | Most expensive |

### Q101. What is a gateway?
**Answer:** A gateway is a network node that connects two networks using different protocols or architectures. It acts as a "gate" between networks, translating protocols as needed. Gateways operate at multiple OSI layers and can connect dissimilar networks (e.g., a LAN to a mainframe network).

### Q102. What is a repeater?
**Answer:** A repeater is a Layer 1 (Physical) device that regenerates and amplifies signals to extend the distance a signal can travel. It does not filter or route data—it simply strengthens and forwards all signals. Repeaters are used to overcome signal degradation over long distances.

### Q103. What is a bridge?
**Answer:** A bridge is a Layer 2 (Data Link) device that connects two or more network segments (LANs). It filters traffic by learning MAC addresses and only forwards frames to the segment where the destination MAC is located, reducing collision domains. Bridges are largely replaced by switches.

### Q104. What is the difference between a switch and a bridge?
**Answer:**
| Switch | Bridge |
|--------|--------|
| Hardware-based, faster | Software-based, slower |
| Many ports (24-48) | Few ports (2-4) |
| Full-duplex | Half-duplex |
| Supports VLANs | No VLAN support |
| Modern, widely used | Legacy device |

### Q105. What is a modem?
**Answer:** A modem (Modulator-Demodulator) is a device that converts digital data from a computer into analog signals for transmission over telephone/cable lines (modulation), and converts incoming analog signals back to digital data (demodulation). Modern modems (DSL, cable) also provide routing functions.

---

## 10. Advanced Networking Concepts

### Q106. What is Software-Defined Networking (SDN)?
**Answer:** SDN is an approach to networking that separates the control plane (decision-making) from the data plane (forwarding). The control plane is centralized in a software controller that programmatically manages the network. Benefits: centralized management, programmability, flexibility, and automation. Protocol: OpenFlow.

### Q107. What is Network Function Virtualization (NFV)?
**Answer:** NFV is the concept of replacing dedicated hardware network appliances (firewalls, load balancers, routers) with software running on general-purpose servers. It reduces costs, increases flexibility, and enables rapid deployment of network services using virtual machines or containers.

### Q108. What is the difference between northbound and southbound APIs in SDN?
**Answer:**
- **Northbound API:** Communication between the SDN controller and the applications/management systems above it. Enables programmability.
- **Southbound API:** Communication between the SDN controller and the network devices (switches) below it. Protocol: OpenFlow.

### Q109. What is QoS (Quality of Service)?
**Answer:** QoS is a set of technologies that manage network traffic to reduce packet loss, latency, and jitter on a network. It prioritizes certain types of traffic (e.g., VoIP, video) over others. Techniques: traffic shaping, prioritization, bandwidth reservation, congestion management.

### Q110. What is MPLS?
**Answer:** MPLS (Multi-Protocol Label Switching) is a routing technique that forwards data based on short labels rather than long network addresses. It operates between Layer 2 and Layer 3. MPLS creates predefined paths (Label Switched Paths) for traffic, enabling fast forwarding, traffic engineering, and VPN support.

### Q111. What is SD-WAN?
**Answer:** SD-WAN (Software-Defined Wide Area Network) applies SDN principles to WANs. It dynamically routes traffic across multiple connection types (broadband, MPLS, LTE) based on application requirements and network conditions. Benefits: reduced costs, improved performance, centralized management, and better reliability.

### Q112. What is a network overlay?
**Answer:** A network overlay is a virtual network built on top of a physical (underlay) network. Overlay networks use tunneling (e.g., VXLAN, GRE) to create isolated logical networks. Examples: VPNs, VXLAN-based data center networks, CDN. Benefits: flexibility, isolation, multi-tenancy.

### Q113. What is the difference between TCP Reno and TCP Tahoe?
**Answer:**
| TCP Tahoe | TCP Reno |
|-----------|----------|
| Goes to slow start on any packet loss | Goes to slow start only on timeout |
| Does not have fast recovery | Has fast recovery |
| On 3 duplicate ACKs: slow start | On 3 duplicate ACKs: halves window (fast recovery) |
| More conservative | More aggressive, better performance |

### Q114. What is network slicing?
**Answer:** Network slicing is a technology (primarily in 5G) that creates multiple isolated virtual networks (slices) on the same physical infrastructure. Each slice is tailored for specific use cases (e.g., IoT, enhanced mobile broadband, ultra-low latency). It enables efficient resource allocation and service isolation.

### Q115. What is the difference between active and passive FTP?
**Answer:**
- **Active FTP:** Client connects to server's port 21 (control). Server initiates data connection FROM port 20 TO client's port. Problematic with firewalls/NAT.
- **Passive FTP:** Client connects to server's port 21 (control). Server tells client a random port; client initiates the data connection to that port. More firewall-friendly.

### Q116. What is BGP path attributes?
**Answer:** BGP uses path attributes to select the best route. Key attributes:
- **AS_PATH:** List of ASs the route has passed through (shorter = preferred).
- **NEXT_HOP:** IP address of the next-hop router.
- **LOCAL_PREF:** Local preference (higher = preferred).
- **MED (Multi-Exit Discriminator):** Hint to external AS about preferred path (lower = preferred).
- **ORIGIN:** How the route was learned (IGP, EGP, Incomplete).

### Q117. What is anycast routing?
**Answer:** Anycast is a routing technique where a single IP address is shared by multiple servers (typically geographically distributed). A packet sent to an anycast address is routed to the "nearest" server (by routing protocol metrics). Used by DNS root servers and CDNs for low-latency, high-availability services.

### Q118. What is the difference between stateful and stateless firewall?
**Answer:**
| Stateless Firewall | Stateful Firewall |
|---------------------|-------------------|
| Examines each packet independently | Tracks connection state |
| Rules based on static criteria | Understands connection context |
| Faster, less memory | Slower, more memory |
| Less intelligent | More intelligent, more secure |
| Cannot handle complex protocols | Can handle complex protocols |

### Q119. What is zero trust networking?
**Answer:** Zero Trust is a security model that assumes no entity (inside or outside the network) should be trusted by default. Every access request must be authenticated, authorized, and continuously validated. Key principles: verify explicitly, least privilege access, assume breach. Reduces lateral movement and insider threats.

### Q120. What is network telemetry?
**Answer:** Network telemetry is the automated collection and transmission of network performance data (latency, packet loss, throughput, jitter) from network devices. Unlike traditional SNMP polling, telemetry uses streaming (push-based) data collection, providing real-time, granular visibility. Used for monitoring, troubleshooting, and analytics in modern networks.

---

## 📌 Quick Revision Tips

- **Memorize the OSI and TCP/IP layers** and the protocols at each layer—this is the most commonly asked question.
- **Know TCP vs UDP inside out**, including the three-way handshake and congestion control.
- **Understand IP addressing**: classes, subnetting, private vs public IP ranges.
- **Learn common port numbers** (HTTP=80, HTTPS=443, DNS=53, FTP=21, SSH=22, SMTP=25).
- **Master routing concepts**: static vs dynamic, distance vector vs link state, RIP vs OSPF vs BGP.
- **Be clear on network devices**: hub vs switch vs router vs bridge—their OSI layers and functions.
- **Study network security basics**: symmetric vs asymmetric encryption, SSL/TLS, firewalls, attacks (MITM, DDoS).
- **For advanced roles**: SDN, NFV, QoS, MPLS, Zero Trust, and network slicing.

---

> **Note:** This document covers the top 100+ Computer Networks interview questions. For hands-on practice, use tools like Wireshark, Nmap, and `ping`/`traceroute` to observe real network behavior.

---

*Compiled with 💙 for aspiring network engineers.*

# 📚 Top 100 Operating Systems Interview Questions & Answers

> A comprehensive collection of the most frequently asked Operating Systems (OS) interview questions with detailed answers.

---

## Table of Contents

1. [OS Basics](#1-os-basics)
2. [Process Management](#2-process-management)
3. [CPU Scheduling](#3-cpu-scheduling)
4. [Process Synchronization](#4-process-synchronization)
5. [Deadlocks](#5-deadlocks)
6. [Memory Management](#6-memory-management)
7. [Virtual Memory](#7-virtual-memory)
8. [File System](#8-file-system)
9. [I/O Management & Disk Scheduling](#9-io-management--disk-scheduling)
10. [Advanced OS Concepts](#10-advanced-os-concepts)

---

## 1. OS Basics

### Q1. What is an Operating System?
**Answer:** An Operating System (OS) is system software that manages computer hardware and software resources and provides common services for computer programs. It acts as an intermediary between users and the hardware. Examples: Windows, Linux, macOS, Android, iOS.

### Q2. What are the main functions of an Operating System?
**Answer:**
1. **Process Management:** Creation, scheduling, and termination of processes.
2. **Memory Management:** Allocation and deallocation of memory.
3. **File Management:** Organizing, storing, and retrieving files.
4. **Device Management:** Managing I/O devices via drivers.
5. **Security & Protection:** Access control and authentication.
6. **Job Accounting:** Tracking resource usage.
7. **Error Detection:** Hardware and software error handling.
8. **Network Management:** Communication between systems.

### Q3. What are the types of Operating Systems?
**Answer:**
1. **Batch OS:** Jobs are batched and processed sequentially (e.g., early IBM mainframes).
2. **Time-Sharing OS:** Multiple users share the system; each gets a time slice (e.g., Unix).
3. **Distributed OS:** Multiple computers work together as a single system (e.g., Amoeba).
4. **Network OS:** Provides networking capabilities (e.g., Windows Server, Novell NetWare).
5. **Real-Time OS (RTOS):** Guarantees response within strict time constraints (e.g., VxWorks, RTLinux).
6. **Mobile OS:** Designed for mobile devices (e.g., Android, iOS).
7. **Embedded OS:** For embedded systems (e.g., IoT devices).

### Q4. What is the difference between 32-bit and 64-bit OS?
**Answer:**
| 32-bit OS | 64-bit OS |
|-----------|----------|
| Can address up to 4 GB RAM | Can address up to 16 Exabytes |
| Processes 32 bits of data at a time | Processes 64 bits at a time |
| Limited memory support | Supports large amounts of RAM |
| Older software compatibility | Requires 64-bit compatible CPU |

### Q5. What is a kernel?
**Answer:** The kernel is the core component of an operating system that has complete control over the system. It manages hardware resources (CPU, memory, I/O devices), provides system calls for applications, and handles interrupts and scheduling. It always resides in main memory.

### Q6. What are the types of kernels?
**Answer:**
1. **Monolithic Kernel:** All OS services run in kernel space (e.g., Linux, older Unix). High performance but less modular.
2. **Microkernel:** Minimal services in kernel; other services run in user space (e.g., Minix, QNX). More modular and secure but slower due to IPC overhead.
3. **Hybrid Kernel:** Combines features of monolithic and microkernels (e.g., Windows, macOS).
4. **Nanokernel:** Even smaller than microkernel; delegates almost everything to user space.
5. **Exokernel:** Provides minimal abstractions; applications manage resources directly.

### Q7. What is the difference between kernel mode and user mode?
**Answer:**
| Kernel Mode | User Mode |
|-------------|----------|
| Full access to hardware | Restricted access |
| Can execute privileged instructions | Cannot execute privileged instructions |
| All kernel code runs here | User applications run here |
| System crashes if error occurs | Application crashes, OS remains stable |
| Also called supervisor mode | Also called restricted mode |

### Q8. What is a system call?
**Answer:** A system call is an interface through which a user-space program requests services from the kernel. It transitions the CPU from user mode to kernel mode. Types:
- **Process Control:** `fork()`, `exec()`, `exit()`, `wait()`
- **File Management:** `open()`, `read()`, `write()`, `close()`
- **Device Management:** `ioctl()`, `read()`, `write()`
- **Information Maintenance:** `getpid()`, `alarm()`, `sleep()`
- **Communication:** `pipe()`, `shmget()`, `mmap()`

### Q9. What is the difference between multiprogramming and multitasking?
**Answer:**
| Multiprogramming | Multitasking |
|-------------------|-------------|
| Multiple programs in memory | CPU switches between tasks rapidly |
| Goal: maximize CPU utilization | Goal: provide responsive interaction |
| One program runs until it blocks | Time-sharing; each task gets a time slice |
| No user interaction | Interactive |

### Q10. What is multiprocessing?
**Answer:** Multiprocessing is the use of two or more CPUs within a single system to execute multiple processes simultaneously. It improves throughput and reliability. Types: symmetric (all processors are equal) and asymmetric (one master, others are slaves).

### Q11. What is the difference between multitasking and multithreading?
**Answer:**
| Multitasking | Multithreading |
|-------------|----------------|
| Multiple processes run concurrently | Multiple threads within a process run concurrently |
| Each process has its own memory space | Threads share the same memory space |
| More overhead (context switching) | Less overhead (lighter context switching) |
| Processes are independent | Threads are dependent on the process |

### Q12. What is a bootstrap program (bootloader)?
**Answer:** A bootstrap program is the first program that runs when a computer is powered on. It is stored in ROM/EEPROM. It initializes the hardware, loads the OS kernel from disk into memory, and starts the OS execution. Examples: GRUB, UEFI.

---

## 2. Process Management

### Q13. What is a process?
**Answer:** A process is a program in execution. It is an active entity (unlike a program which is passive). A process includes the program code, current activity (program counter, registers), stack, heap, and data sections. Each process has a unique Process ID (PID).

### Q14. What are the states of a process?
**Answer:**
1. **New:** Process is being created.
2. **Ready:** Process is waiting to be assigned to a processor.
3. **Running:** Process instructions are being executed.
4. **Waiting (Blocked):** Process is waiting for an event (I/O, resource).
5. **Terminated:** Process has finished execution.

Additional states: **Ready Suspend** (ready but swapped out of memory) and **Blocked Suspend** (waiting and swapped out).

### Q15. What is a Process Control Block (PCB)?
**Answer:** A PCB (also called Task Control Block) is a data structure maintained by the OS for each process. It contains:
- **Process State:** Current state (ready, running, etc.)
- **Program Counter:** Address of the next instruction.
- **CPU Registers:** Contents of all registers.
- **CPU Scheduling Information:** Priority, scheduling queue pointers.
- **Memory Management Information:** Page tables, base/limit registers.
- **Accounting Information:** CPU time used, time limits.
- **I/O Status:** Open files, allocated I/O devices.

### Q16. What is the difference between a program and a process?
**Answer:**
| Program | Process |
|---------|---------|
| Passive entity (stored on disk) | Active entity (in memory) |
| No program counter or registers | Has program counter and registers |
| Longer lifespan (until deleted) | Shorter lifespan (until execution ends) |
| Requires memory space to become a process | Created from a program |
| Single copy | Multiple processes from one program |

### Q17. What is context switching?
**Answer:** Context switching is the process of saving the state (context) of the currently running process and loading the saved state of the next process to run. The OS stores the PCB of the current process and restores the PCB of the next process. It introduces overhead as no useful work is done during the switch.

### Q18. What is the difference between process and thread?
**Answer:**
| Process | Thread |
|---------|--------|
| Independent program in execution | Smallest unit of execution within a process |
| Has its own memory space | Shares memory with other threads in the process |
| Heavyweight (more overhead) | Lightweight (less overhead) |
| Inter-process communication is expensive | Inter-thread communication is fast |
| Context switch is slower | Context switch is faster |
| Created using fork() | Created using pthread_create() |

### Q19. What are the types of threads?
**Answer:**
1. **User-Level Threads:** Managed entirely by the user-level library; the OS is unaware of them. Fast to create and switch, but a blocking system call blocks the entire process. Examples: POSIX pthreads (when using user-level scheduling).
2. **Kernel-Level Threads:** Managed by the OS kernel. The kernel is aware of each thread and can schedule them independently. Slower to create but can run on multiple CPUs. Examples: Windows threads, Linux pthreads (1:1 model).
3. **Hybrid Threads:** Combination of both (e.g., Solaris M:N model).

### Q20. What are the components of a process?
**Answer:**
1. **Stack:** Stores local variables, function calls, return addresses.
2. **Heap:** Dynamic memory allocation during runtime.
3. **Data Section:** Global and static variables.
4. **Text (Code) Section:** The compiled program code (instructions).
5. **Program Counter:** Points to the next instruction to execute.

### Q21. What is inter-process communication (IPC)?
**Answer:** IPC is a mechanism that allows processes to communicate and synchronize their actions. Since each process has its own address space, IPC mechanisms are needed. Common IPC methods:
1. **Pipes** (named and unnamed)
2. **Message Queues**
3. **Shared Memory**
4. **Semaphores**
5. **Sockets**
6. **Signals**
7. **Memory-mapped files**

### Q22. What is a pipe in OS?
**Answer:** A pipe is an IPC mechanism that allows one-way communication between two related processes. Data written to the write end of the pipe by one process is read from the read end by another. Types:
- **Anonymous (Unnamed) Pipe:** Used between parent and child processes.
- **Named Pipe (FIFO):** Can be used between unrelated processes; exists as a file in the filesystem.

### Q23. What is shared memory in IPC?
**Answer:** Shared memory is the fastest IPC mechanism where two or more processes share a common region of memory. One process writes to the shared region and others read from it. Synchronization (using semaphores or mutexes) is required to prevent race conditions. The OS maps the same physical memory pages into the virtual address space of each process.

### Q24. What is the difference between fork() and exec()?
**Answer:**
| fork() | exec() |
|--------|--------|
| Creates a new (child) process | Replaces current process image with a new program |
| Returns child PID to parent, 0 to child | Does not return on success (replaces process) |
| Child is a copy of parent | Completely replaces code, data, stack |
| Creates duplicate address space | No new process is created |

### Q25. What is an orphan process?
**Answer:** An orphan process is a process whose parent process has terminated or finished, but the child process is still running. The orphan process is adopted by the `init` process (PID 1), which reaps it when it terminates. This prevents zombie processes.

### Q26. What is a zombie process?
**Answer:** A zombie process (defunct process) is a process that has completed execution but still has an entry in the process table. This happens when the parent hasn't yet called `wait()` to read the child's exit status. The process retains its PID and some status info until the parent reaps it. If the parent doesn't call `wait()`, zombies accumulate and can exhaust PID space.

### Q27. What is a daemon process?
**Answer:** A daemon is a background process that runs without user interaction, typically providing system services. Daemons are usually started at boot time and run continuously. Examples: `sshd` (SSH server), `httpd` (web server), `crond` (task scheduler). They are created by forking and then detaching from the controlling terminal.

### Q28. What is the difference between a process and a daemon?
**Answer:**
| Process | Daemon |
|---------|--------|
| Any running program | A special background process |
| Usually has a terminal | No controlling terminal |
| Interactive or background | Non-interactive |
| Short or long-lived | Long-lived, runs continuously |

---

## 3. CPU Scheduling

### Q29. What is CPU scheduling?
**Answer:** CPU scheduling is the process of determining which process in the ready queue should be allocated the CPU next. The goal is to maximize CPU utilization, throughput, and fairness while minimizing waiting time, response time, and turnaround time. Scheduling can be preemptive or non-preemptive.

### Q30. What is the difference between preemptive and non-preemptive scheduling?
**Answer:**
| Preemptive | Non-Preemptive |
|-----------|----------------|
| CPU can be taken away from a running process | Process keeps CPU until it finishes or blocks |
| Higher overhead due to context switches | Lower overhead |
| Better response time | Better throughput |
| Can lead to starvation | No starvation (if no priorities) |
| Examples: Round Robin, SRTF | Examples: FCFS, SJF (non-preemptive) |

### Q31. What is FCFS scheduling?
**Answer:** First-Come, First-Served (FCFS) is the simplest non-preemptive scheduling algorithm. Processes are executed in the order they arrive in the ready queue. It's easy to implement but can cause the **convoy effect**—short processes wait behind a long process, leading to high average waiting time.

### Q32. What is SJF (Shortest Job First) scheduling?
**Answer:** SJF is a scheduling algorithm that selects the process with the smallest estimated burst (execution) time. It gives the minimum average waiting time of all scheduling algorithms. However, it requires knowledge of future burst times and can cause **starvation** of long processes. It can be preemptive (SRTF) or non-preemptive.

### Q33. What is SRTF (Shortest Remaining Time First)?
**Answer:** SRTF is the preemptive version of SJF. When a new process arrives, if its burst time is shorter than the remaining time of the currently running process, the running process is preempted. SRTF provides optimal average waiting time but has high context-switch overhead and can cause starvation.

### Q34. What is Round Robin (RR) scheduling?
**Answer:** Round Robin is a preemptive scheduling algorithm where each process gets a fixed time slice (quantum). When the quantum expires, the process is preempted and added to the end of the ready queue. If the quantum is large, RR behaves like FCFS; if small, it has high context-switch overhead. A typical quantum is 10–100 ms.

### Q35. What is Priority Scheduling?
**Answer:** Priority Scheduling assigns a priority to each process, and the CPU is allocated to the highest-priority process. It can be preemptive or non-preemptive. **Problem:** Low-priority processes may starve. **Solution:** **Aging**—gradually increasing the priority of waiting processes over time.

### Q36. What is Multilevel Queue Scheduling?
**Answer:** Multilevel Queue Scheduling divides the ready queue into multiple separate queues based on process type (e.g., system processes, interactive, batch). Each queue has its own scheduling algorithm and priority. Processes are permanently assigned to a queue. Higher-priority queues are served before lower-priority ones.

### Q37. What is Multilevel Feedback Queue Scheduling?
**Answer:** Multilevel Feedback Queue (MLFQ) is an extension of multilevel queues where processes can **move between queues** based on their behavior. I/O-bound processes are moved to higher-priority queues, while CPU-bound processes are demoted. This adapts to process behavior and prevents starvation by using aging.

### Q38. What are the CPU scheduling criteria/metrics?
**Answer:**
1. **CPU Utilization:** Percentage of time the CPU is busy (should be high).
2. **Throughput:** Number of processes completed per unit time (should be high).
3. **Turnaround Time:** Total time from submission to completion (should be low).
4. **Waiting Time:** Time spent waiting in the ready queue (should be low).
5. **Response Time:** Time from request to first response (should be low, especially for interactive systems).

### Q39. What is the convoy effect?
**Answer:** The convoy effect occurs in FCFS scheduling when one long-running process causes all other short processes to wait. This is analogous to a slow vehicle blocking faster vehicles on a one-lane road. It significantly increases average waiting time.

### Q40. What is the difference between turnaround time and waiting time?
**Answer:**
- **Turnaround Time:** Total time from process submission to completion = Burst Time + Waiting Time.
- **Waiting Time:** Time the process spends waiting in the ready queue = Turnaround Time − Burst Time.

---

## 4. Process Synchronization

### Q41. What is process synchronization?
**Answer:** Process synchronization is the coordination of execution of multiple processes to ensure data consistency when accessing shared resources. Without synchronization, race conditions can occur where the final result depends on the order of execution. Tools: mutexes, semaphores, monitors, condition variables.

### Q42. What is a race condition?
**Answer:** A race condition occurs when two or more processes/threads access shared data concurrently and the final outcome depends on the order of execution. For example, if two processes simultaneously read a shared variable, modify it, and write it back, the result can be incorrect. Prevention: mutual exclusion using locks.

### Q43. What is the Critical Section Problem?
**Answer:** The Critical Section Problem involves designing a protocol so that when one process is executing in its critical section (accessing shared resources), no other process can enter its critical section. Requirements:
1. **Mutual Exclusion:** Only one process in the critical section at a time.
2. **Progress:** If no process is in the critical section, a process that wants to enter should be able to.
3. **Bounded Waiting:** A bound must exist on the number of times other processes can enter their critical sections before a waiting process is allowed in.

### Q44. What is a mutex (mutual exclusion)?
**Answer:** A mutex is a locking mechanism that ensures only one process or thread can access a shared resource at a time. A mutex has two states: locked and unlocked. A process acquires (locks) the mutex before entering the critical section and releases (unlocks) it when leaving. If the mutex is already locked, the process waits.

### Q45. What is a semaphore?
**Answer:** A semaphore is a synchronization tool using an integer variable accessed through two atomic operations: `wait()` (P operation) and `signal()` (V operation). Types:
- **Binary Semaphore:** Value 0 or 1 (similar to mutex).
- **Counting Semaphore:** Value can range over a wider domain; used to control access to multiple instances of a resource.

### Q46. What is the difference between a mutex and a semaphore?
**Answer:**
| Mutex | Semaphore |
|-------|-----------|
| Binary (locked/unlocked) | Can be counting or binary |
| Owned by the thread that locks it | No ownership concept |
| Used for mutual exclusion | Used for signaling and resource counting |
| Only the owner can unlock | Any process can signal |
| Simpler, lower overhead | More flexible |

### Q47. What is Peterson's solution?
**Answer:** Peterson's solution is a classical software-based solution to the critical section problem for two processes. It uses two shared variables: `flag[2]` (indicates interest) and `turn` (indicates whose turn it is). A process sets its flag, sets turn to the other process, and waits while the other process's flag is set AND it's the other's turn.

### Q48. What is a monitor?
**Answer:** A monitor is a high-level synchronization construct that encapsulates shared data and operations. Only one process can be active inside the monitor at a time. Monitors use condition variables (`wait()` and `signal()`) for synchronization. They are easier to use than semaphores because mutual exclusion is automatically enforced. Used in Java (`synchronized`), Python.

### Q49. What is the Producer-Consumer problem?
**Answer:** The Producer-Consumer (Bounded Buffer) problem involves two types of processes: producers that generate data and put it in a shared buffer, and consumers that remove and process data from the buffer. Synchronization is needed to ensure:
- Producers don't add data when the buffer is full.
- Consumers don't remove data when the buffer is empty.
- No race conditions on the buffer.
Solution: Use semaphores (`full`, `empty`) and a mutex.

### Q50. What is the Readers-Writers problem?
**Answer:** The Readers-Writers problem involves multiple processes accessing a shared data resource:
- **Readers:** Can read simultaneously (no conflict).
- **Writers:** Need exclusive access (no other readers or writers).
Solutions:
1. **First variant:** Readers have priority (can cause writer starvation).
2. **Second variant:** Writers have priority (can cause reader starvation).
Solution: Use semaphores and shared counters.

### Q51. What is the Dining Philosophers problem?
**Answer:** The Dining Philosophers problem involves N philosophers sitting around a table, alternating between thinking and eating. Each needs two forks (left and right) to eat, but there are only N forks. The challenge is to prevent deadlock (all pick up the left fork simultaneously and wait for the right). Solutions: resource hierarchy, arbitrator, limiting diners, Chandy/Misra solution.

### Q52. What are the conditions for the Critical Section Problem?
**Answer:**
1. **Mutual Exclusion:** At most one process can be in the critical section at any time.
2. **Progress:** If no process is executing in its critical section and some processes wish to enter, only processes not in their remainder sections can participate, and this cannot be postponed indefinitely.
3. **Bounded Waiting:** There exists a bound on the number of times other processes can enter their critical sections before a waiting process is allowed to enter.

---

## 5. Deadlocks

### Q53. What is a deadlock?
**Answer:** A deadlock is a situation in which two or more processes are unable to proceed because each is waiting for a resource held by another, creating a circular dependency. No process can make progress, and external intervention (e.g., killing a process) is required. Example: Process A holds Resource 1 and waits for Resource 2; Process B holds Resource 2 and waits for Resource 1.

### Q54. What are the four necessary conditions for deadlock (Coffman conditions)?
**Answer:**
1. **Mutual Exclusion:** Resources cannot be shared; only one process can use a resource at a time.
2. **Hold and Wait:** A process holds at least one resource while waiting to acquire additional resources held by others.
3. **No Preemption:** Resources cannot be forcibly taken away; they must be released voluntarily.
4. **Circular Wait:** There exists a circular chain of processes, each waiting for a resource held by the next process in the chain.

All four conditions must hold simultaneously for a deadlock to occur.

### Q55. What are the methods for handling deadlocks?
**Answer:**
1. **Deadlock Prevention:** Ensure at least one Coffman condition cannot hold.
2. **Deadlock Avoidance:** The OS dynamically checks if granting a resource could lead to deadlock (e.g., Banker's Algorithm).
3. **Deadlock Detection and Recovery:** Allow deadlocks to occur, detect them, and recover (by killing processes or rolling back).
4. **Deadlock Ignorance (Ostrich Approach):** Ignore deadlocks; used by most general-purpose OSs (e.g., Linux, Windows).

### Q56. What is deadlock prevention?
**Answer:** Deadlock prevention ensures at least one of the four Coffman conditions cannot hold:
1. **Mutual Exclusion:** Make resources sharable (not always possible).
2. **Hold and Wait:** Require processes to request all resources at once.
3. **No Preemption:** Allow preemption of resources.
4. **Circular Wait:** Assign a total ordering to resources and require processes to request them in order.

### Q57. What is the Banker's Algorithm?
**Answer:** The Banker's Algorithm is a deadlock avoidance algorithm that checks if granting a resource request leaves the system in a **safe state**. It simulates allocation and checks if all processes can complete (safe sequence exists). If yes, the request is granted; if no (unsafe state), the process must wait. It requires knowing the maximum resource needs of all processes in advance.

### Q58. What is a safe state?
**Answer:** A safe state is a state in which the system can allocate resources to each process (up to its maximum) in some order and still avoid deadlock. A safe sequence is an ordering of processes such that each can get its needed resources, complete, and return resources for the next. If no safe sequence exists, the state is **unsafe** (but not necessarily deadlocked).

### Q59. What is deadlock detection?
**Answer:** Deadlock detection involves the OS periodically checking for circular wait conditions in the resource allocation graph. If a deadlock is detected, recovery methods include:
1. **Process Termination:** Abort one or more processes (abort all, or one at a time until deadlock is resolved).
2. **Resource Preemption:** Take resources from processes and give them to others (may cause rollback).

### Q60. What is the difference between deadlock prevention and deadlock avoidance?
**Answer:**
| Deadlock Prevention | Deadlock Avoidance |
|---------------------|-------------------|
| Restricts resource requests | Allows requests but checks safety |
| Done before execution | Done dynamically at runtime |
| Low resource utilization | Better resource utilization |
| No runtime overhead | Runtime overhead for checking |
| Breaks one Coffman condition | Uses algorithms like Banker's |

### Q61. What is a Resource Allocation Graph (RAG)?
**Answer:** A Resource Allocation Graph is a directed graph used to describe deadlocks. It contains:
- **Process nodes (circles)** and **Resource nodes (rectangles)**.
- **Request edge:** Process → Resource (process is requesting a resource).
- **Assignment edge:** Resource → Process (resource is allocated to a process).

If the graph contains **no cycles**, there is no deadlock. If it contains a cycle, a deadlock *may* exist (definitely exists if each resource has only one instance).

---

## 6. Memory Management

### Q62. What is memory management?
**Answer:** Memory management is the process of controlling and coordinating computer memory, assigning portions (blocks) to running programs, and freeing memory when no longer needed. It involves tracking memory usage, allocating and deallocating memory, and ensuring efficient use of available memory.

### Q63. What are the memory allocation techniques?
**Answer:**
1. **Fixed Partitioning (Static):** Memory divided into fixed-size partitions; each process assigned to a partition. Simple but causes internal fragmentation.
2. **Variable Partitioning (Dynamic):** Partitions created dynamically to fit processes. No internal fragmentation but causes external fragmentation.
3. **Paging:** Memory divided into fixed-size pages; processes divided into pages. No external fragmentation.
4. **Segmentation:** Memory divided into variable-size segments based on logical divisions (code, data, stack).

### Q64. What is internal fragmentation?
**Answer:** Internal fragmentation occurs when a process is allocated a block of memory that is larger than needed, and the excess space within the block is wasted. This happens in fixed-size partitioning. The wasted space is internal to the allocated block and cannot be used by other processes.

### Q65. What is external fragmentation?
**Answer:** External fragmentation occurs when free memory is broken into small, non-contiguous blocks that are too small to satisfy allocation requests, even though the total free memory is sufficient. This happens in variable-size partitioning. Solutions: compaction (moving processes to create contiguous space) or paging.

### Q66. What is compaction?
**Answer:** Compaction is a technique to reduce external fragmentation by moving all allocated memory blocks to one end of memory, creating a single large free block. It is time-consuming and requires all processes to be relocatable (dynamic relocation). The OS must pause processes during compaction.

### Q67. What is paging?
**Answer:** Paging is a memory management scheme that eliminates external fragmentation by dividing physical memory into fixed-size blocks called **frames** and logical memory into blocks of the same size called **pages**. When a process is executed, its pages are loaded into any available frames. The page table maps logical page numbers to physical frame numbers.

### Q68. What is a page table?
**Answer:** A page table is a data structure that maps logical (virtual) page numbers to physical frame numbers. Each process has its own page table. The page table is stored in main memory, and the Page Table Base Register (PTBR) points to it. A Translation Lookaside Buffer (TLB) caches recent translations for faster access.

### Q69. What is segmentation?
**Answer:** Segmentation is a memory management technique where memory is divided into variable-size segments based on logical divisions of a program (e.g., code, data, stack). Each segment has a name, length, and base address. The segment table maps segment numbers to physical addresses. Advantage: reflects the user's view of the program.

### Q70. What is the difference between paging and segmentation?
**Answer:**
| Paging | Segmentation |
|--------|-------------|
| Fixed-size blocks (pages) | Variable-size blocks (segments) |
| No external fragmentation | No internal fragmentation |
| Hardware-oriented | User/programmer-oriented |
| Page table maps pages to frames | Segment table maps segments to memory |
| Invisible to the user | Visible to the user |

### Q71. What is swapping?
**Answer:** Swapping is the process of moving a process from main memory to secondary storage (swap space on disk) and vice versa. It allows more processes to run than can fit in physical memory. When memory is full, a process is swapped out; when it needs to run, it's swapped back in. Modern systems use paging-based swapping.

### Q72. What is the difference between logical and physical address?
**Answer:**
| Logical Address (Virtual) | Physical Address |
|---------------------------|-----------------|
| Generated by the CPU | Actual address in RAM |
| Also called virtual address | Also called real address |
| Visible to the user/process | Invisible to the user |
| Translated by MMU | Set by hardware |
| Same in compile time, different at runtime | Determined at runtime by MMU |

### Q73. What is a Memory Management Unit (MMU)?
**Answer:** The MMU is a hardware component that translates logical (virtual) addresses to physical addresses. It uses the page table to perform this translation. The MMU also handles memory protection, cache management, and TLB operations. It is located between the CPU and main memory.

---

## 7. Virtual Memory

### Q74. What is virtual memory?
**Answer:** Virtual memory is a memory management technique that allows a process to use more memory than is physically available. It uses disk space (swap space) as an extension of RAM. Only the currently needed pages are kept in physical memory; others are stored on disk and loaded on demand. This enables running larger programs and more processes simultaneously.

### Q75. What is demand paging?
**Answer:** Demand paging is a virtual memory technique where pages are loaded into physical memory only when they are actually needed (demanded by the process). When a process accesses a page not in memory, a **page fault** occurs, and the OS loads the page from disk. This reduces memory usage and startup time.

### Q76. What is a page fault?
**Answer:** A page fault occurs when a process accesses a page that is not currently in physical memory (it's on disk). The OS handles the page fault by:
1. Checking if the reference is valid (in the process's address space).
2. Finding a free frame (or evicting one using a page replacement algorithm).
3. Reading the page from disk into the frame.
4. Updating the page table.
5. Restarting the instruction that caused the fault.

### Q77. What is a page replacement algorithm?
**Answer:** A page replacement algorithm determines which page to evict from physical memory when a page fault occurs and no free frames are available. The goal is to minimize the number of page faults. Common algorithms: FIFO, LRU, Optimal, Clock (Second Chance).

### Q78. What is the FIFO page replacement algorithm?
**Answer:** FIFO (First-In, First-Out) replaces the oldest page in memory. It is simple to implement but can suffer from **Belady's Anomaly**—increasing the number of frames can actually increase the number of page faults. It may also evict frequently used pages.

### Q79. What is the LRU page replacement algorithm?
**Answer:** LRU (Least Recently Used) replaces the page that has not been used for the longest time. It approximates the optimal algorithm by assuming that pages used recently will be used again soon. LRU can be implemented using counters or stacks. It does not suffer from Belady's Anomaly but is expensive to implement in hardware.

### Q80. What is the Optimal page replacement algorithm?
**Answer:** The Optimal (OPT/MIN) algorithm replaces the page that will not be used for the longest time in the future. It gives the lowest possible page fault rate but is impractical because it requires future knowledge of the reference string. It is used as a benchmark to compare other algorithms.

### Q81. What is the Clock (Second Chance) algorithm?
**Answer:** The Clock algorithm (also called Second Chance) is an approximation of LRU. It uses a reference (use) bit for each page. When a page needs to be replaced, the algorithm checks the bit in a circular queue:
- If the bit is 0, the page is replaced.
- If the bit is 1, it's set to 0, and the page is given a "second chance."

This is more efficient than LRU while providing similar performance.

### Q82. What is Belady's Anomaly?
**Answer:** Belady's Anomaly is a phenomenon observed in some page replacement algorithms (like FIFO) where increasing the number of available frames can lead to an *increase* in the number of page faults. It occurs because the FIFO algorithm does not consider the frequency or recency of page usage. LRU and Optimal algorithms do not exhibit this anomaly.

### Q83. What is thrashing?
**Answer:** Thrashing occurs when a system spends more time paging (swapping pages in and out of memory) than executing actual instructions. It happens when there are too few frames available for the active processes, causing constant page faults. Solutions: increase physical memory, reduce degree of multiprogramming, use working set model, or page fault frequency control.

### Q84. What is the working set model?
**Answer:** The working set model is a memory management concept that tracks the set of pages a process is actively using (the working set). The OS ensures each process has enough frames to hold its working set. If the total working sets exceed physical memory, the OS suspends (swaps out) some processes to prevent thrashing.


### Q85. What is the difference between a page and a frame?
**Answer:**
| Page | Frame |
|------|-------|
| Logical (virtual) memory block | Physical (RAM) memory block |
| Fixed size (e.g., 4 KB) | Same size as pages |
| Part of the process's virtual address space | Part of physical memory |
| Referred to by virtual page number | Referred to by frame number |
| Stored on disk when not in memory | Located in RAM |

---

## 8. File System

### Q86. What is a file system?
**Answer:** A file system is a method and data structure that the OS uses to control how data is stored and retrieved on a storage device. It organizes files into directories, manages metadata (permissions, timestamps, sizes), and provides an interface for creating, reading, writing, and deleting files. Examples: ext4, NTFS, FAT32, APFS, ZFS.

### Q87. What are the types of files?
**Answer:**
1. **Regular File:** Contains user data (text, binary).
2. **Directory File:** Contains information about other files (a folder).
3. **Character Special File:** Represents character devices (e.g., keyboard, terminal).
4. **Block Special File:** Represents block devices (e.g., disk drives).
5. **Pipe (FIFO) File:** Used for inter-process communication.
6. **Symbolic Link:** Points to another file.
7. **Socket:** Used for network communication.

### Q88. What are file access methods?
**Answer:**
1. **Sequential Access:** Data is accessed in order, from beginning to end. Simple but slow for random access. Used by magnetic tape.
2. **Direct (Random) Access:** Data can be accessed at any position directly. Used by disk drives.
3. **Indexed Access:** An index is used to find specific records quickly. Used by databases.
4. **Indexed Sequential Access:** Combines sequential and indexed access (e.g., ISAM).

### Q89. What is the difference between a hard link and a soft (symbolic) link?
**Answer:**
| Hard Link | Soft Link (Symlink) |
|-----------|---------------------|
| Points directly to the inode (data) | Points to the file path (name) |
| Cannot link across filesystems | Can link across filesystems |
| Cannot link to directories | Can link to directories |
| Original file deletion: link still works | Original file deletion: link breaks (dangling) |
| Same inode number as original | Different inode number |

### Q90. What is an inode?
**Answer:** An inode (index node) is a data structure in Unix-like file systems that stores metadata about a file (except its name and data). It includes: file type, permissions, owner, group, size, timestamps, number of links, and pointers to data blocks. Each file has a unique inode number. The filename is stored in the directory entry, not the inode.

### Q91. What is disk allocation in file systems?
**Answer:** Disk allocation methods determine how disk blocks are allocated to files:
1. **Contiguous Allocation:** Each file occupies a contiguous set of blocks. Fast access but causes fragmentation.
2. **Linked Allocation:** Each block contains a pointer to the next block. No fragmentation but slow random access.
3. **Indexed Allocation:** An index block contains pointers to all data blocks. Fast random access but index overhead.

### Q92. What are the common file system structures?
**Answer:**
1. **Boot Control Block:** Contains info to boot the OS from the volume.
2. **Volume Control Block (Superblock):** Contains volume details (number of blocks, free blocks, etc.).
3. **Directory Structure:** Organizes files in a hierarchical tree.
4. **File Control Block (FCB/Inode):** Contains file metadata (permissions, size, location).
5. **Free Space Management:** Tracks free disk blocks (bitmaps, linked lists).

### Q93. What is journaling in file systems?
**Answer:** Journaling is a technique where the file system logs changes to a journal (log) before applying them to the main file system. If a crash occurs, the journal is used to restore consistency. Types: metadata-only journaling (ext3 default) and full data journaling (ext4 with `data=journal`). Benefits: fast recovery, data integrity. Examples: ext3, ext4, NTFS, XFS.

---

## 9. I/O Management & Disk Scheduling

### Q94. What is I/O management?
**Answer:** I/O management is the OS component that controls and manages input/output devices (keyboards, displays, disks, printers, network interfaces). It provides a uniform interface to access diverse devices, handles device drivers, manages buffers and caches, and performs error handling. The I/O subsystem uses interrupts and DMA for efficient data transfer.

### Q95. What is the difference between polling and interrupts?
**Answer:**
| Polling | Interrupts |
|---------|-----------|
| CPU repeatedly checks device status | Device signals CPU when ready |
| Wastes CPU cycles on busy-waiting | CPU can do other work while waiting |
| Simpler hardware | Requires interrupt controller |
| Less efficient | More efficient |
| Used in simple embedded systems | Used in most modern systems |

### Q96. What is DMA (Direct Memory Access)?
**Answer:** DMA is a feature that allows peripheral devices to transfer data directly to/from main memory without CPU intervention. A DMA controller manages the transfer, freeing the CPU for other tasks. The CPU initiates the transfer, and the DMA controller sends an interrupt when complete. DMA significantly improves performance for large data transfers (e.g., disk I/O).

### Q97. What is a device driver?
**Answer:** A device driver is a specialized software component that provides an interface between the OS and a specific hardware device. It translates generic OS I/O requests into device-specific commands. Drivers are typically provided by hardware manufacturers and are kernel modules. They handle device initialization, data transfer, and error handling.

### Q98. What is a buffer? What is buffering?
**Answer:** A buffer is a temporary memory area used to hold data during transfer between devices or processes of different speeds. Buffering:
- **Single Buffer:** One buffer; OS stores data, then process reads it.
- **Double Buffer:** Two buffers; while one is read, the other is filled.
- **Circular Buffer:** Multiple buffers in a ring; useful for streaming data.

Benefits: speed mismatch handling, device independence, and copy semantics.

### Q99. What is spooling?
**Answer:** Spooling (Simultaneous Peripheral Operations On-Line) is a technique where data is temporarily stored on disk before being sent to a slow output device (e.g., printer). Multiple processes can send print jobs simultaneously; the spooler processes them sequentially. Spooling allows processes to continue execution without waiting for the slow device.

### Q100. What are the disk scheduling algorithms?
**Answer:**
1. **FCFS (First-Come, First-Served):** Services requests in order of arrival. Simple but causes long seek times.
2. **SSTF (Shortest Seek Time First):** Services the request closest to the current head position. Can cause starvation of far requests.
3. **SCAN (Elevator):** Head moves in one direction servicing requests, then reverses at the end.
4. **C-SCAN (Circular SCAN):** Like SCAN but only services in one direction; jumps back to the start without servicing.
5. **LOOK:** Like SCAN but reverses at the last request, not the disk end.
6. **C-LOOK:** Like C-SCAN but reverses at the last request.

### Q101. What is the difference between SCAN and C-SCAN?
**Answer:**
| SCAN | C-SCAN |
|------|--------|
| Head moves back and forth | Head moves in one direction only |
| Services requests in both directions | Services only in one direction; jumps back |
| More uniform wait times | More uniform wait times for requests near edges |
| Both directions are efficient | Only one direction is efficient |

### Q102. What is SSTF disk scheduling?
**Answer:** SSTF (Shortest Seek Time First) selects the disk I/O request that requires the least head movement from the current position. It reduces total seek time compared to FCFS but can cause **starvation** of requests far from the head, as closer requests keep arriving and being serviced first.

### Q103. What is the difference between synchronous and asynchronous I/O?
**Answer:**
| Synchronous I/O | Asynchronous I/O |
|-----------------|-----------------|
| Calling process blocks until I/O completes | Calling process continues execution |
| Simpler programming model | More complex |
| Lower throughput (waiting) | Higher throughput (overlap) |
| Used for blocking system calls | Used for non-blocking/overlapped I/O |

---

## 10. Advanced OS Concepts

### Q104. What is a distributed operating system?
**Answer:** A distributed operating system manages a group of independent computers and makes them appear to the user as a single system. It provides transparent access to resources across the network, handles distributed file systems, and coordinates processes across machines. Examples: Amoeba, Inferno, Google's systems.

### Q105. What is a real-time operating system (RTOS)?
**Answer:** An RTOS is designed to process data and respond within strict time constraints (deadlines). Types:
- **Hard RTOS:** Missing a deadline is catastrophic (e.g., airbag systems, pacemakers).
- **Firm RTOS:** Occasional missed deadlines are acceptable but degrade quality.
- **Soft RTOS:** Deadlines are important but not critical (e.g., video streaming).
Examples: VxWorks, FreeRTOS, QNX, RTLinux.

### Q106. What is the difference between a real-time OS and a general-purpose OS?
**Answer:**
| General-Purpose OS | Real-Time OS |
|---------------------|-------------|
| Optimized for throughput and fairness | Optimized for determinism and deadlines |
| No strict timing guarantees | Guaranteed response within deadlines |
| Scheduling: priority + fairness | Scheduling: priority-based, preemptive |
| Large, feature-rich | Small, efficient |
| Examples: Windows, Linux | Examples: VxWorks, QNX |

### Q107. What is cloud computing in the context of OS?
**Answer:** Cloud computing relies on OS-level virtualization (containers, hypervisors) to provide scalable, on-demand computing resources. The OS manages:
- **Virtual Machines (VMs):** Full OS instances on hypervisors (Type 1: bare metal; Type 2: hosted).
- **Containers:** Lightweight virtualization using OS-level isolation (Docker, Kubernetes). No separate kernel.
- **Resource allocation:** CPU, memory, storage across tenants.

### Q108. What is a hypervisor?
**Answer:** A hypervisor (Virtual Machine Monitor) is software that creates and manages virtual machines. Types:
- **Type 1 (Bare Metal):** Runs directly on hardware (e.g., VMware ESXi, Xen, Hyper-V).
- **Type 2 (Hosted):** Runs on top of a host OS (e.g., VirtualBox, VMware Workstation).
The hypervisor allocates physical resources to VMs and provides isolation between them.

### Q109. What is the difference between virtualization and containerization?
**Answer:**
| Virtualization (VM) | Containerization |
|---------------------|------------------|
| Each VM has its own OS kernel | Shares the host OS kernel |
| Heavyweight (full OS per VM) | Lightweight (only app + libraries) |
| Strong isolation | Weaker isolation |
| Slower startup (minutes) | Fast startup (seconds) |
| Higher resource overhead | Lower resource overhead |
| Examples: VMware, Hyper-V | Examples: Docker, Kubernetes |

### Q110. What is a microkernel architecture?
**Answer:** A microkernel architecture minimizes the kernel to only essential services (IPC, scheduling, basic memory management). All other services (file system, device drivers, network stack) run as separate processes in user space. Benefits: modularity, security, easier to maintain. Drawbacks: performance overhead from IPC. Examples: Minix, QNX, L4.

### Q111. What is an exokernel?
**Answer:** An exokernel is an OS architecture that provides minimal abstractions. Instead of hiding hardware, it securely exposes hardware resources to applications, which manage them directly through library operating systems (libOS). This allows applications to optimize resource usage. It is a research concept (e.g., MIT Aegis).

### Q112. What are namespaces in OS (Linux containers)?
**Answer:** Namespaces are a Linux kernel feature that provides isolation for process resources, forming the basis of containers. Types:
- **PID:** Process ID isolation.
- **Network:** Independent network interfaces and routing.
- **Mount:** Filesystem isolation.
- **UTS:** Hostname isolation.
- **IPC:** Inter-process communication isolation.
- **User:** UID/GID mapping.
- **Cgroup:** Cgroup isolation.

### Q113. What are cgroups (control groups)?
**Answer:** cgroups is a Linux kernel feature that limits, accounts for, and isolates resource usage (CPU, memory, disk I/O, network) of process groups. Combined with namespaces, cgroups form the foundation of container technologies like Docker. They allow fine-grained control over resource allocation to prevent any single process from monopolizing system resources.

### Q114. What is the difference between symmetric (SMP) and asymmetric multiprocessing (ASMP)?
**Answer:**
| SMP | ASMP |
|-----|------|
| All processors are equal | One master processor controls others |
| Each processor can run any task | Slaves only execute assigned tasks |
| Better load balancing | Simpler but less efficient |
| OS runs on any processor | OS runs only on master |
| Example: Modern multicore systems | Example: Early multiprocessor systems |

### Q115. What is NUMA (Non-Uniform Memory Access)?
**Answer:** NUMA is a multiprocessor memory architecture where each processor has its own local memory, but can also access other processors' memory over a shared bus. Access to local memory is faster than remote memory. NUMA-aware OS scheduling assigns processes to processors near their memory to reduce latency. Used in large multi-socket servers.

### Q116. What is the difference between a monolithic kernel and a microkernel?
**Answer:**
| Monolithic Kernel | Microkernel |
|-------------------|-------------|
| All OS services in kernel space | Minimal services in kernel; rest in user space |
| Faster (no IPC overhead) | Slower (IPC for services) |
| Large kernel size | Small kernel size |
| Less secure (all in kernel mode) | More secure (isolation) |
| Harder to maintain | Easier to maintain/extend |
| Examples: Linux, Unix | Examples: Minix, QNX, L4 |

### Q117. What is system booting?
**Answer:** System booting is the process of starting a computer. Steps:
1. **Power-On:** CPU starts executing from ROM (BIOS/UEFI).
2. **POST (Power-On Self-Test):** Hardware check.
3. **Bootloader:** BIOS/UEFI loads the bootloader (e.g., GRUB) from disk.
4. **Kernel Loading:** Bootloader loads the OS kernel into memory.
5. **Init Process:** Kernel starts the first process (`init` or `systemd`).
6. **Services & Login:** System services start, login prompt appears.

### Q118. What is the difference between BIOS and UEFI?
**Answer:**
| BIOS | UEFI |
|------|------|
| Legacy firmware interface | Modern replacement for BIOS |
| 16-bit, limited to 1 MB addressable | 32/64-bit, larger addressable memory |
| MBR partitioning (2 TB limit) | GPT partitioning (large disk support) |
| Text-based interface | Graphical interface |
| Slower boot | Faster boot |
| No networking | Networking support |

### Q119. What is a system call interface?
**Answer:** The system call interface is the API through which user-space programs request kernel services. When a program makes a system call:
1. The program executes a special instruction (e.g., `syscall` on x86, `int 0x80` on older x86).
2. The CPU switches from user mode to kernel mode.
3. The kernel looks up the system call number in the system call table.
4. The corresponding kernel function is executed.
5. The result is returned to the program and the CPU switches back to user mode.
Examples: POSIX API (Unix/Linux), Win32 API (Windows).

### Q120. What is the difference between a thread switch and a process switch?
**Answer:**
| Thread Switch | Process Switch |
|---------------|----------------|
| Switches between threads of the same process | Switches between different processes |
| Same address space (no TLB flush) | Different address space (TLB flush required) |
| Faster (less state to save) | Slower (full context save/restore) |
| Shares memory, files, and resources | Each process has separate resources |
| Lower overhead | Higher overhead |

---

## 📌 Quick Revision Tips

- **Know the OS fundamentals cold:** kernel types, system calls, user vs kernel mode.
- **Master process management:** process states, PCB, context switching, fork/exec.
- **Understand all CPU scheduling algorithms** (FCFS, SJF, SRTF, Round Robin, Priority, MLFQ) and be able to calculate waiting/turnaround time.
- **Memorize the four Coffman conditions** for deadlock and know prevention vs avoidance (Banker's Algorithm).
- **Be clear on synchronization problems:** Producer-Consumer, Readers-Writers, Dining Philosophers.
- **Know memory management:** paging, segmentation, virtual memory, page replacement algorithms (FIFO, LRU, Optimal, Clock).
- **Understand thrashing, Belady's anomaly, and the working set model.**
- **Learn disk scheduling algorithms** (FCFS, SSTF, SCAN, C-SCAN, LOOK, C-LOOK).
- **For advanced roles:** virtualization, containers, hypervisors, NUMA, SMP, microkernels.

---

> **Note:** This document covers the top 100+ Operating Systems interview questions. For hands-on practice, use Linux commands (`ps`, `top`, `htop`, `vmstat`, `strace`) to observe OS concepts in action.

---

*Compiled with 💙 for aspiring systems engineers.*

# Top C++ and OOP Interview Questions

---

## 📋 Table of Contents

1. [C++ Basics](#1-c-basics)
2. [C++ Memory Management](#2-c-memory-management)
3. [C++ Pointers & References](#3-c-pointers--references)
4. [C++ Functions](#4-c-functions)
5. [C++ Standard Template Library (STL)](#5-c-standard-template-library-stl)
6. [C++ Advanced Concepts](#6-c-advanced-concepts)
7. [Object-Oriented Programming (OOP)](#7-object-oriented-programming-oop)
8. [OOP Design & Patterns](#8-oop-design--patterns)
9. [Coding / Problem-Solving Questions](#9-coding--problem-solving-questions)

---

## 1. C++ Basics

### Q1. What is C++? What are its key features?
**Answer:**
C++ is a general-purpose, compiled, statically typed programming language developed by Bjarne Stroustrup as an extension of the C language. It supports procedural, object-oriented, and generic programming paradigms.

**Key features:**
- Object-Oriented Programming support
- Rich Standard Template Library (STL)
- Low-level memory manipulation (pointers)
- Multiple inheritance support
- Operator overloading
- Exception handling
- Templates (generic programming)
- Namespace support
- Strong type checking

---

### Q2. What is the difference between C and C++?
| Feature | C | C++ |
|---|---|---|
| Paradigm | Procedural | Multi-paradigm (procedural, OOP, generic) |
| Data security | Less secure | Encapsulation provides security |
| Functions in structures | Not allowed | Allowed |
| Namespace | Not supported | Supported |
| Exception handling | Not built-in | `try/catch` built-in |
| Overloading | Not supported | Function & operator overloading |
| Inheritance | Not supported | Supported |
| `bool` type | Not native (C99 added) | Native |
| Input/Output | `scanf`/`printf` | `cin`/`cout` (streams) |

---

### Q4. What is the difference between `#include "..."` and `#include <...>`?
- `#include <header>` — searches in **system/standard include directories**.
- `#include "header"` — searches in the **current directory first**, then falls back to system directories.

---

### Q5. What is `namespace`? Why is it used?
**Answer:**
A namespace is a declarative region that provides scope to identifiers (variables, functions, classes) to avoid name collisions.

```cpp
namespace Math {
    int add(int a, int b) { return a + b; }
}

int result = Math::add(3, 4);
```

`using namespace std;` brings all names from `std` into the current scope (generally discouraged in headers).

---

### Q6. What is the difference between `typedef` and `using`?
- `typedef` — traditional C-style type aliasing.
- `using` (C++11) — modern alias declaration, supports templates.

```cpp
typedef unsigned long ulong;       // old style
using ulong = unsigned long;       // new style (preferred)

// using supports templates, typedef does not:
template<typename T> using Vec = std::vector<T>;
```

---

## 2. C++ Memory Management

### Q7. What is the difference between `new`/`delete` and `malloc`/`free`?
| Feature | `new`/`delete` | `malloc`/`free` |
|---|---|---|
| Language | C++ | C / C++ |
| Returns | Typed pointer | `void*` (needs cast) |
| Calls constructor/destructor | Yes | No |
| Failure | Throws `bad_alloc` | Returns `NULL` |
| Size calculation | Automatic | Manual (`sizeof`) |
| Overridable | Yes | No |

---

### Q8. What are stack and heap memory?
- **Stack**: Fast, automatic storage for local variables. Managed by the compiler (LIFO). Limited size.
- **Heap**: Dynamic memory allocated at runtime using `new`/`malloc`. Manually managed. Larger but slower.

```cpp
void example() {
    int a = 10;              // stack
    int* p = new int(20);    // heap
    delete p;                // must free manually
}
```

---

### Q9. What is a memory leak? How do you prevent it?
**Answer:** A memory leak occurs when dynamically allocated memory is not freed, causing the program to consume increasing memory.

**Prevention:**
- Always pair `new` with `delete` (and `new[]` with `delete[]`).
- Use **smart pointers** (`std::unique_ptr`, `std::shared_ptr`).
- Use **RAII** (Resource Acquisition Is Initialization).
- Use tools like Valgrind or AddressSanitizer.

---

### Q10. What are smart pointers? Explain their types.
**Answer:** Smart pointers are wrapper classes that manage dynamically allocated memory automatically.

| Type | Description |
|---|---|
| `std::unique_ptr` | Exclusive ownership; cannot be copied, only moved |
| `std::shared_ptr` | Shared ownership via reference counting |
| `std::weak_ptr` | Non-owning reference to a `shared_ptr` (breaks cycles) |
| `std::auto_ptr` (deprecated) | Old, problematic; removed in C++17 |

```cpp
std::unique_ptr<int> up = std::make_unique<int>(10);
std::shared_ptr<int> sp = std::make_shared<int>(20);
std::weak_ptr<int> wp = sp;
```

---

### Q11. What is RAII?
**Answer:** RAII (Resource Acquisition Is Initialization) is a C++ programming technique where resource acquisition is tied to object lifetime. Resources are acquired in the constructor and released in the destructor, ensuring proper cleanup even when exceptions occur.

```cpp
class FileGuard {
    FILE* f;
public:
    FileGuard(const char* path) : f(fopen(path, "r")) {}
    ~FileGuard() { if (f) fclose(f); }
};
```

---

## 3. C++ Pointers & References

### Q12. What is the difference between a pointer and a reference?
| Feature | Pointer | Reference |
|---|---|---|
| Reassignable | Yes | No |
| Can be null | Yes | No |
| Requires initialization | No | Yes |
| Arithmetic | Allowed | Not allowed |
| Memory address | Has its own | Alias (no separate storage) |
| Syntax | `*p`, `p->` | Direct use like a variable |

---

### Q13. What is a dangling pointer? How to avoid it?
**Answer:** A dangling pointer points to memory that has been freed or deallocated.

**Avoidance:**
- Set pointer to `nullptr` after `delete`.
- Use smart pointers.
- Avoid returning pointers to local variables.

```cpp
int* p = new int(5);
delete p;
p = nullptr;  // avoid dangling
```

---

### Q14. What is a void pointer (`void*`)?
**Answer:** A `void*` is a generic pointer that can point to any data type but cannot be dereferenced without casting.

```cpp
int x = 10;
void* vp = &x;
int* ip = static_cast<int*>(vp);
```

---

### Q15. What is the difference between `const int*`, `int* const`, and `const int* const`?
- `const int* p` — pointer to const int; **data is const**, pointer can change.
- `int* const p` — const pointer to int; **pointer is const**, data can change.
- `const int* const p` — both pointer and data are const.

```cpp
int x = 10, y = 20;

const int* p1 = &x;   // *p1 = 15;  // ERROR
p1 = &y;              // OK

int* const p2 = &x;   // p2 = &y;   // ERROR
*p2 = 15;             // OK

const int* const p3 = &x; // both const
```

---

## 4. C++ Functions

### Q16. What is function overloading?
**Answer:** Multiple functions with the same name but different parameter lists (type, count, or order). Resolved at compile time by name mangling.

```cpp
int add(int a, int b) { return a + b; }
double add(double a, double b) { return a + b; }
int add(int a, int b, int c) { return a + b + c; }
```

---

### Q17. What is function overriding?
**Answer:** A derived class redefines a virtual function from the base class with the same signature. Resolved at runtime (dynamic dispatch).

```cpp
class Base {
public:
    virtual void show() { cout << "Base"; }
};

class Derived : public Base {
public:
    void show() override { cout << "Derived"; }
};
```

---

### Q18. What is the difference between overloading and overriding?
| Feature | Overloading | Overriding |
|---|---|---|
| Scope | Same class | Base & derived class |
| Signature | Must differ | Must be same |
| Binding | Compile-time | Runtime |
| Keyword | None | `virtual` / `override` |

---

### Q19. What are inline functions?
**Answer:** A function preceded by `inline` suggests the compiler to replace the call with the function body, avoiding function call overhead.

```cpp
inline int square(int x) { return x * x; }
```
**Note:** The compiler may ignore the request. Virtual functions and recursive functions typically cannot be inlined.

---

### Q20. What is a lambda expression?
**Answer:** An anonymous function object introduced in C++11.

```cpp
auto add = [](int a, int b) -> int { return a + b; };
int result = add(3, 4);

// With capture
int factor = 10;
auto multiply = [factor](int x) { return x * factor; };
```

**Capture modes:**
- `[]` — no capture
- `[=]` — capture all by value
- `[&]` — capture all by reference
- `[x]` — capture `x` by value
- `[&x]` — capture `x` by reference

---

## 5. C++ Standard Template Library (STL)

### Q21. What are the main components of STL?
1. **Containers** — data structures (`vector`, `list`, `map`, `set`, `deque`, `stack`, `queue`)
2. **Algorithms** — functions (`sort`, `find`, `copy`, `accumulate`)
3. **Iterators** — objects that traverse containers (`begin()`, `end()`)
4. **Functors** — function objects (overloaded `operator()`)
5. **Allocators** — memory management for containers

---

### Q22. What is the difference between `std::vector` and `std::list`?
| Feature | `vector` | `list` |
|---|---|---|
| Underlying structure | Dynamic array | Doubly linked list |
| Random access | O(1) | O(n) |
| Insertion/deletion at end | O(1) amortized | O(1) |
| Insertion/deletion in middle | O(n) | O(1) (given iterator) |
| Memory | Contiguous | Non-contiguous |
| Cache friendliness | High | Low |

---

### Q23. What is the difference between `std::map` and `std::unordered_map`?
| Feature | `map` | `unordered_map` |
|---|---|---|
| Underlying structure | Red-Black Tree | Hash Table |
| Ordering | Sorted by key | No ordering |
| Search | O(log n) | O(1) average |
| Insertion | O(log n) | O(1) average |
| Header | `<map>` | `<unordered_map>` |

---

### Q24. What is an iterator? What are its types?
**Answer:** An iterator is an object that points to an element in a container and provides a way to traverse it.

**Categories (from weakest to strongest):**
1. **Input iterator** — read-only, forward (`istream_iterator`)
2. **Output iterator** — write-only, forward (`ostream_iterator`)
3. **Forward iterator** — read/write, forward (`forward_list`)
4. **Bidirectional iterator** — forward + backward (`list`, `map`, `set`)
5. **Random access iterator** — direct access (`vector`, `deque`, `array`)

---

### Q25. What is `std::move` and move semantics?
**Answer:** `std::move` casts an lvalue to an rvalue reference, enabling move semantics — transferring resources instead of copying.

```cpp
std::vector<int> v1 = {1, 2, 3};
std::vector<int> v2 = std::move(v1);  // v1 is now empty, no deep copy
```

---

## 6. C++ Advanced Concepts

### Q26. What are templates? Explain function and class templates.
**Answer:** Templates enable generic programming — writing code that works with any type.

```cpp
// Function template
template <typename T>
T maxVal(T a, T b) { return (a > b) ? a : b; }

// Class template
template <typename T>
class Stack {
    std::vector<T> data;
public:
    void push(T val) { data.push_back(val); }
    T pop() { T val = data.back(); data.pop_back(); return val; }
};
```

---

### Q27. What is template specialization?
**Answer:** Providing a specific implementation for a particular type.

```cpp
template <typename T>
T maxVal(T a, T b) { return (a > b) ? a : b; }

// Full specialization for const char*
template <>
const char* maxVal(const char* a, const char* b) {
    return (strcmp(a, b) > 0) ? a : b;
}
```

---

### Q28. What is the `virtual` keyword? How do virtual functions work?
**Answer:** `virtual` enables runtime polymorphism. The compiler creates a **vtable** (virtual table) per class and a **vptr** (virtual pointer) per object. When a virtual function is called through a base pointer, the vtable is consulted to find the correct derived function.

```cpp
class Base {
public:
    virtual void draw() { cout << "Base"; }
    virtual ~Base() {}  // virtual destructor!
};
```

---

### Q29. What is a pure virtual function? What is an abstract class?
**Answer:** A pure virtual function has no implementation and is declared with `= 0`. A class with at least one pure virtual function is **abstract** and cannot be instantiated.

```cpp
class Shape {
public:
    virtual double area() = 0;  // pure virtual
    virtual ~Shape() {}
};

class Circle : public Shape {
    double r;
public:
    Circle(double r) : r(r) {}
    double area() override { return 3.14159 * r * r; }
};
```

---

### Q30. Why is a virtual destructor needed?
**Answer:** When deleting a derived object through a base pointer, a non-virtual destructor causes **undefined behavior** (only the base destructor is called, leaking derived resources). A virtual destructor ensures the correct destructor chain is invoked.

```cpp
class Base {
public:
    virtual ~Base() {}  // ensures proper cleanup
};
```

---

### Q31. What is the diamond problem? How is it resolved in C++?
**Answer:** The diamond problem occurs with multiple inheritance when a class inherits from two classes that both inherit from the same base, creating ambiguity.

```
      A
     / \
    B   C
     \ /
      D
```

**Solution:** Virtual inheritance.

```cpp
class A { public: int x; };
class B : virtual public A {};
class C : virtual public A {};
class D : public B, public C {};  // only one A subobject
```

---

### Q32. What are the different types of casting in C++?
| Cast | Description |
|---|---|
| `static_cast` | Standard compile-time conversion between compatible types |
| `dynamic_cast` | Safe downcast in polymorphic hierarchies (runtime check, returns `nullptr` on failure) |
| `const_cast` | Adds or removes `const` / `volatile` |
| `reinterpret_cast` | Reinterprets bit pattern (unsafe, low-level) |
| C-style cast `(type)expr` | Tries `const_cast` → `static_cast` → `reinterpret_cast` (avoid in C++) |

---

### Q33. What is exception handling in C++?
**Answer:** Mechanism to handle runtime errors using `try`, `catch`, and `throw`.

```cpp
try {
    if (denominator == 0)
        throw std::runtime_error("Division by zero");
    result = numerator / denominator;
} catch (const std::exception& e) {
    std::cerr << "Error: " << e.what() << std::endl;
}
```

**Key points:**
- Catch by reference to avoid slicing.
- Destructors should not throw exceptions.
- `noexcept` (C++11) specifies a function does not throw.

---

### Q34. What is the Rule of Three / Rule of Five?
**Answer:**
- **Rule of Three**: If you define any of destructor, copy constructor, or copy assignment operator, you should define all three.
- **Rule of Five** (C++11): Also include move constructor and move assignment operator.

```cpp
class Resource {
    int* data;
public:
    Resource();                          // constructor
    ~Resource();                         // 1. destructor
    Resource(const Resource& other);     // 2. copy constructor
    Resource& operator=(const Resource& other); // 3. copy assignment
    Resource(Resource&& other) noexcept;  // 4. move constructor
    Resource& operator=(Resource&& other) noexcept; // 5. move assignment
};
```

---

### Q35. What is the Rule of Zero?
**Answer:** Design classes so that the compiler-generated special member functions are correct — use RAII types like `std::vector`, `std::string`, and smart pointers as members, eliminating the need to manually write any of the five special functions.

---


## 7. Object-Oriented Programming (OOP)

### Q36. What are the four pillars of OOP?
1. **Encapsulation** — Bundling data and methods; hiding internal state.
2. **Abstraction** — Exposing essential features; hiding implementation details.
3. **Inheritance** — Deriving new classes from existing ones (code reuse).
4. **Polymorphism** — Same interface, different behaviors (overloading, overriding).

---

### Q37. What is encapsulation? Give an example.
**Answer:** Encapsulation is the bundling of data (variables) and methods (functions) into a single unit (class) and restricting direct access to internal state.

```cpp
class BankAccount {
private:
    double balance;  // hidden
public:
    void deposit(double amount) { if (amount > 0) balance += amount; }
    double getBalance() const { return balance; }
};
```

---

### Q38. What is abstraction? How does it differ from encapsulation?
| Abstraction | Encapsulation |
|---|---|
| Hides implementation complexity | Hides internal data/state |
| Achieved via abstract classes / interfaces | Achieved via access specifiers |
| Design-level concept | Implementation-level concept |
| Focuses on **what** an object does | Focuses on **how** it does it |

---

### Q39. What is inheritance? What are its types?
**Answer:** Inheritance allows a class (derived) to acquire properties and behaviors from another class (base).

**Types:**
1. **Single** — One base, one derived.
2. **Multiple** — Multiple bases, one derived.
3. **Multilevel** — A → B → C.
4. **Hierarchical** — One base, multiple derived.
5. **Hybrid** — Combination of the above.

```cpp
class Animal { public: void breathe() { } };
class Dog : public Animal { public: void bark() { } };  // single
```

---

### Q40. What are the access specifiers in C++?
| Specifier | Same class | Derived class | Outside |
|---|---|---|---|
| `public` | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ❌ |
| `private` | ✅ | ❌ | ❌ |

---

### Q41. What is polymorphism? Explain its types.
**Answer:** Polymorphism allows the same entity to behave differently in different contexts.

**Types:**
1. **Compile-time (static)** — Function overloading, operator overloading, templates.
2. **Runtime (dynamic)** — Virtual function overriding via base pointers/references.

```cpp
// Runtime polymorphism
Base* obj = new Derived();
obj->show();  // calls Derived::show() if virtual
```

---

### Q42. What is the difference between static and dynamic binding?
| Static Binding | Dynamic Binding |
|---|---|
| Resolved at compile time | Resolved at runtime |
| Non-virtual functions | Virtual functions |
| Faster | Slight overhead (vtable lookup) |
| Default function calls | Via base pointer/reference |

---

### Q43. What is an interface in C++?
**Answer:** An interface is an abstract class with **only pure virtual functions** (no data members, no implemented methods). C++ has no `interface` keyword; it's achieved via pure virtual functions.

```cpp
class Drawable {
public:
    virtual void draw() = 0;
    virtual ~Drawable() = default;
};
```

---

### Q44. What is a friend function / friend class?
**Answer:** A `friend` can access private and protected members of a class.

```cpp
class Box {
    int width;
    friend void printWidth(Box b);  // friend function
    friend class BoxHelper;          // friend class
};

void printWidth(Box b) {
    cout << b.width;  // can access private member
}
```
**Note:** Friendship is not inherited, not transitive, and breaks encapsulation — use sparingly.

---

### Q45. What is operator overloading? Give an example.
**Answer:** Defining how operators behave for user-defined types.

```cpp
class Complex {
    double real, imag;
public:
    Complex(double r, double i) : real(r), imag(i) {}
    Complex operator+(const Complex& other) const {
        return Complex(real + other.real, imag + other.imag);
    }
};

Complex a(1, 2), b(3, 4);
Complex c = a + b;  // (4, 6)
```

**Operators that cannot be overloaded:** `::`, `.*`, `.`, `?:`, `sizeof`

---

## 8. OOP Design & Patterns

### Q46. What is the difference between "is-a" and "has-a" relationships?
- **Is-a (Inheritance)**: `Dog` is an `Animal` → `class Dog : public Animal`
- **Has-a (Composition)**: `Car` has an `Engine` → `Engine` is a member of `Car`

**Rule of thumb:** Prefer composition over inheritance (favor flexibility, avoid tight coupling).

---

### Q47. Explain the SOLID principles.
| Principle | Description |
|---|---|
| **S** — Single Responsibility | A class should have one reason to change |
| **O** — Open/Closed | Open for extension, closed for modification |
| **L** — Liskov Substitution | Subtypes must be substitutable for base types |
| **I** — Interface Segregation | Many specific interfaces > one general interface |
| **D** — Dependency Inversion | Depend on abstractions, not concretions |

---

### Q48. What are design patterns? Name common ones.
**Answer:** Design patterns are reusable solutions to common software design problems.

**Creational:**
- Singleton — One instance only
- Factory Method — Create objects without specifying exact class
- Abstract Factory — Families of related objects
- Builder — Step-by-step construction of complex objects

**Structural:**
- Adapter — Bridge incompatible interfaces
- Decorator — Add behavior dynamically
- Facade — Simplified interface to a complex system
- Proxy — Placeholder/surrogate for access control

**Behavioral:**
- Observer — Publish/subscribe notification
- Strategy — Interchangeable algorithms
- Command — Encapsulate a request as an object
- State — Behavior changes with internal state

---

### Q49. Implement the Singleton pattern in C++.
```cpp
class Singleton {
private:
    static std::unique_ptr<Singleton> instance;
    Singleton() = default;
public:
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;

    static Singleton& getInstance() {
        if (!instance)
            instance = std::unique_ptr<Singleton>(new Singleton());
        return *instance;
    }
};
std::unique_ptr<Singleton> Singleton::instance = nullptr;

// Thread-safe (Meyers' Singleton, C++11+):
class Singleton2 {
    Singleton2() = default;
public:
    static Singleton2& getInstance() {
        static Singleton2 instance;  // thread-safe in C++11
        return instance;
    }
};
```

---

### Q50. What is composition vs. aggregation vs. association?
| Relationship | Description | Example |
|---|---|---|
| **Composition** | Strong "part-of"; parts die with the whole | House & Room |
| **Aggregation** | Weak "has-a"; parts can exist independently | Team & Player |
| **Association** | General "uses-a" relationship | Teacher & Student |

---

## 9. Coding / Problem-Solving Questions

### Q51. Implement a custom `String` class with copy and move semantics.
```cpp
class MyString {
    char* data;
    size_t len;
public:
    MyString(const char* s = "") {
        len = strlen(s);
        data = new char[len + 1];
        strcpy(data, s);
    }
    ~MyString() { delete[] data; }

    // Copy constructor
    MyString(const MyString& other) : len(other.len) {
        data = new char[len + 1];
        strcpy(data, other.data);
    }

    // Copy assignment
    MyString& operator=(const MyString& other) {
        if (this != &other) {
            delete[] data;
            len = other.len;
            data = new char[len + 1];
            strcpy(data, other.data);
        }
        return *this;
    }

    // Move constructor
    MyString(MyString&& other) noexcept : data(other.data), len(other.len) {
        other.data = nullptr;
        other.len = 0;
    }

    // Move assignment
    MyString& operator=(MyString&& other) noexcept {
        if (this != &other) {
            delete[] data;
            data = other.data;
            len = other.len;
            other.data = nullptr;
            other.len = 0;
        }
        return *this;
    }
};
```

---

### Q52. Implement a simple smart pointer (unique_ptr-like).
```cpp
template <typename T>
class UniquePtr {
    T* ptr;
public:
    explicit UniquePtr(T* p = nullptr) : ptr(p) {}
    ~UniquePtr() { delete ptr; }

    UniquePtr(const UniquePtr&) = delete;
    UniquePtr& operator=(const UniquePtr&) = delete;

    UniquePtr(UniquePtr&& other) noexcept : ptr(other.ptr) {
        other.ptr = nullptr;
    }
    UniquePtr& operator=(UniquePtr&& other) noexcept {
        if (this != &other) {
            delete ptr;
            ptr = other.ptr;
            other.ptr = nullptr;
        }
        return *this;
    }

    T& operator*() const { return *ptr; }
    T* operator->() const { return ptr; }
    T* get() const { return ptr; }
    T* release() { T* tmp = ptr; ptr = nullptr; return tmp; }
};
```

---

### Q53. Implement a virtual function example demonstrating runtime polymorphism.
```cpp
#include <iostream>
class Shape {
public:
    virtual double area() const = 0;
    virtual ~Shape() = default;
};

class Rectangle : public Shape {
    double w, h;
public:
    Rectangle(double w, double h) : w(w), h(h) {}
    double area() const override { return w * h; }
};

class Circle : public Shape {
    double r;
public:
    Circle(double r) : r(r) {}
    double area() const override { return 3.14159 * r * r; }
};

// Usage:
// Shape* s = new Circle(5);
// std::cout << s->area();  // prints Circle's area
```

---

### Q54. Reverse a linked list (common coding question).
```cpp
struct Node {
    int val;
    Node* next;
    Node(int v) : val(v), next(nullptr) {}
};

Node* reverse(Node* head) {
    Node* prev = nullptr;
    Node* curr = head;
    while (curr) {
        Node* next = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```

---

### Q55. What is the output of this code? (Common tricky question)
```cpp
#include <iostream>
class Base {
public:
    Base() { cout << "Base ctor\n"; }
    virtual ~Base() { cout << "Base dtor\n"; }
};
class Derived : public Base {
public:
    Derived() { cout << "Derived ctor\n"; }
    ~Derived() override { cout << "Derived dtor\n"; }
};

int main() {
    Base* obj = new Derived();
    delete obj;
}
```
**Output:**
```
Base ctor
Derived ctor
Derived dtor
Base dtor
```
**Explanation:** Construction is base-to-derived; destruction is derived-to-base (because the destructor is `virtual`).

---

## 📌 Quick Reference: C++ Keywords & Concepts

| Concept | Keyword/Feature |
|---|---|
| Compile-time polymorphism | Overloading, templates |
| Runtime polymorphism | `virtual` functions |
| Abstract class | Pure virtual (`= 0`) |
| Memory management | `new`/`delete`, smart pointers |
| Type casting | `static_cast`, `dynamic_cast`, `const_cast`, `reinterpret_cast` |
| Exception handling | `try`, `catch`, `throw`, `noexcept` |
| Generic programming | `template` |
| Move semantics | `std::move`, rvalue reference (`&&`) |
| Perfect forwarding | `std::forward` |
| Null pointer | `nullptr` (C++11) |
| Compile-time constant | `constexpr` |
| Type inference | `auto`, `decltype` |

---

> **Tip:** Practice writing code on paper or a whiteboard — many interviews require coding without an IDE. Focus on understanding *why* concepts exist, not just *how* to use them.

---

## 10. Medium-Level C++ Questions

### Q56. What is the difference between `std::array` and `std::vector`?
| Feature | `std::array` | `std::vector` |
|---|---|---|
| Size | Fixed (compile-time) | Dynamic (runtime) |
| Memory | Stack (contiguous) | Heap (contiguous) |
| Size overhead | None | Stores capacity + size |
| Copy | Value semantics (copies all elements) | Value semantics (deep copy) |
| Header | `<array>` | `<vector>` |
| Use case | Fixed-size, small arrays | Growable containers |

---

### Q57. What is the difference between `std::deque` and `std::vector`?
| Feature | `vector` | `deque` |
|---|---|---|
| Memory | Single contiguous block | Multiple fixed-size blocks |
| Front insertion | O(n) | O(1) |
| Back insertion | O(1) amortized | O(1) |
| Middle insertion | O(n) | O(n) |
| Random access | O(1) | O(1) (slightly more indirection) |
| Iterator invalidation | On reallocation | On insertion at either end |

---

### Q58. What is the difference between `std::set` and `std::multiset`?
- `std::set` — stores **unique** sorted keys.
- `std::multiset` — allows **duplicate** keys, still sorted.

```cpp
std::set<int> s = {1, 2, 2, 3};        // {1, 2, 3}
std::multiset<int> ms = {1, 2, 2, 3}; // {1, 2, 2, 3}
```

---

### Q59. What is the difference between `std::pair` and `std::tuple`?
- `std::pair` — holds exactly **two** values of possibly different types.
- `std::tuple` — holds **N** values of possibly different types.

```cpp
std::pair<int, std::string> p(1, "hello");
std::tuple<int, double, std::string> t(1, 3.14, "world");

// Access
std::get<0>(t);  // 1
auto [x, y, z] = t;  // structured binding (C++17)
```

---

### Q60. What is the difference between `std::function` and function pointers?
| Feature | `std::function` | Function pointer |
|---|---|---|
| Can store | Any callable (lambdas, functors, member functions) | Only free/static functions |
| Overhead | Slight (type erasure, possible heap alloc) | Minimal |
| Flexibility | High | Low |
| Syntax | `std::function<int(int)>` | `int (*fp)(int)` |

```cpp
std::function<int(int)> f = [](int x) { return x * 2; };
```

---

### Q61. What is the difference between `std::bind` and lambdas?
**Answer:** Both create callable objects, but lambdas are preferred in modern C++.

```cpp
// std::bind
auto add5 = std::bind(std::plus<int>(), std::placeholders::_1, 5);

// Lambda (preferred)
auto add5 = [](int x) { return x + 5; };
```
Lambdas are more readable, often faster (compiler can inline), and support captures more naturally.

---

### Q62. What is the difference between `std::sort` and `std::stable_sort`?
- `std::sort` — O(n log n), **not stable** (equal elements may be reordered).
- `std::stable_sort` — O(n log² n) or O(n log n) with extra memory, **stable** (preserves relative order of equal elements).

---


### Q63. What is `emplace_back` vs `push_back`?
- `push_back` — copies/moves an existing object into the container.
- `emplace_back` — constructs the object **in-place** using forwarded arguments, avoiding temporary objects.

```cpp
std::vector<std::pair<int, std::string>> v;
v.push_back(std::make_pair(1, "hello"));  // creates temp, then moves
v.emplace_back(1, "hello");                // constructs in-place (faster)
```

---

### Q64. What is the difference between `std::string` and C-style strings (`char*`)?
| Feature | `std::string` | C-string (`char*`) |
|---|---|---|
| Memory management | Automatic | Manual |
| Length | `s.size()` / `s.length()` | `strlen(s)` (O(n)) |
| Bounds safety | `at()` throws | No bounds checking |
| Concatenation | `+`, `+=` | `strcat` (manual buffer) |
| Null terminator | Internal, managed | Required at end |

---

### Q65. What is the difference between `std::unique_lock` and `std::lock_guard`?
| Feature | `lock_guard` | `unique_lock` |
|---|---|---|
| Overhead | Minimal | Slightly more |
| Can be unlocked/locked again | No | Yes |
| Can be moved | No | Yes |
| Supports `defer_lock` | No | Yes |
| Use case | Simple scoped locking | Complex locking (condition variables, deferred lock) |

```cpp
std::mutex m;
{
    std::lock_guard<std::mutex> lk(m);  // locked until scope end
}
{
    std::unique_lock<std::mutex> lk(m);
    lk.unlock();  // can unlock early
    lk.lock();    // can re-lock
}
```

---

### Q66. What is the difference between `std::atomic` and `std::mutex`?
- `std::atomic` — lock-free atomic operations on a single variable (for simple types). No OS-level blocking.
- `std::mutex` — OS-level synchronization primitive. Heavier but can protect critical sections with multiple operations.

```cpp
std::atomic<int> counter{0};
counter++;  // atomic, no lock needed

// vs
std::mutex m;
{
    std::lock_guard<std::mutex> lk(m);
    counter++;  // protected by mutex
}
```

---

### Q67. What is the difference between `std::thread` and `std::async`?
| Feature | `std::thread` | `std::async` |
|---|---|---|
| Return value | No direct return | Returns `std::future` |
| Exception propagation | Terminates program if uncaught | Propagated to `future::get()` |
| Launch policy | Always creates thread | May run synchronously (`std::launch::deferred`) |
| Management | Manual `join`/`detach` | Automatic |

```cpp
auto fut = std::async(std::launch::async, [](int x) { return x * 2; }, 42);
int result = fut.get();  // 84
```

---

### Q68. What is a condition variable? How does it work?
**Answer:** A condition variable allows threads to wait for a condition to become true. It must be used with a mutex.

```cpp
std::mutex m;
std::condition_variable cv;
bool ready = false;

// Waiting thread
{
    std::unique_lock<std::mutex> lk(m);
    cv.wait(lk, [] { return ready; });  // releases mutex while waiting
}

// Notifying thread
{
    std::lock_guard<std::mutex> lk(m);
    ready = true;
}
cv.notify_one();  // or notify_all()
```

**Key:** `cv.wait` atomically releases the mutex and blocks; on wakeup it re-acquires the mutex. Spurious wakeups are possible, hence the predicate form.

---

## 11. Advanced C++ Questions (Quant / HFT Level)

### Q69. What is cache locality and why does it matter in HFT?
**Answer:** Cache locality refers to accessing memory in a pattern that exploits the CPU cache. Modern CPUs fetch memory in cache lines (typically 64 bytes). Accessing contiguous memory (e.g., `std::vector`) is much faster than scattered memory (e.g., `std::list`) due to cache hits.

**Implications for HFT:**
- Prefer `std::vector` / `std::array` over linked structures.
- Use **Structure of Arrays (SoA)** instead of Array of Structures (AoS) for data-parallel access.
- Avoid pointer-chasing (linked lists, trees with node pointers).
- Align data to cache line boundaries.

```cpp
// AoS — poor cache utilization when processing only one field
struct Tick { double price; int volume; long timestamp; };
std::vector<Tick> ticks;

// SoA — better: sequential access to prices fits in cache
struct TickData {
    std::vector<double> prices;
    std::vector<int> volumes;
    std::vector<long> timestamps;
};
```

---

### Q70. What is false sharing? How do you prevent it?
**Answer:** False sharing occurs when multiple threads write to different variables that reside on the **same cache line**, causing cache invalidation and performance degradation even though no actual data is shared.

**Prevention:** Pad data to align to cache line boundaries.

```cpp
struct alignas(64) PaddedCounter {  // 64 = typical cache line size
    std::atomic<int> value{0};
    char padding[60];  // ensure each counter is on its own cache line
};

// Each thread writes to its own PaddedCounter — no false sharing
```

---

### Q71. What is memory ordering in `std::atomic`? Explain the memory orders.
**Answer:** Atomic operations can specify memory ordering constraints:

| Order | Description |
|---|---|
| `memory_order_relaxed` | No ordering guarantees, only atomicity |
| `memory_order_acquire` | No reads/writes can be reordered before this load |
| `memory_order_release` | No reads/writes can be reordered after this store |
| `memory_order_acq_rel` | Both acquire and release (for read-modify-write) |
| `memory_order_seq_cst` | Sequentially consistent (default, strongest, slowest) |
| `memory_order_consume` | Like acquire but only for data-dependent ops (deprecated) |

```cpp
std::atomic<bool> ready{false};
int data = 0;

// Thread 1
data = 42;
ready.store(true, std::memory_order_release);

// Thread 2
while (!ready.load(std::memory_order_acquire));
assert(data == 42);  // guaranteed, not stale
```

---

### Q72. What is lock-free programming? What are the challenges?
**Answer:** Lock-free programming uses atomic operations so that at least one thread always makes progress, without using mutexes.

**Challenges:**
- **ABA problem** — value changes A→B→A, CAS succeeds incorrectly.
- **Memory reclamation** — safe freeing of nodes in lock-free data structures.
- **Memory ordering** — must use correct memory orders to avoid data races.
- **Starvation** — individual threads may starve (only system-wide progress guaranteed).
- **Complexity** — extremely hard to get right and debug.

```cpp
// Lock-free stack using CAS
template <typename T>
class LockFreeStack {
    struct Node { T data; Node* next; };
    std::atomic<Node*> head{nullptr};
public:
    void push(T val) {
        Node* n = new Node{std::move(val), nullptr};
        n->next = head.load(std::memory_order_relaxed);
        while (!head.compare_exchange_weak(n->next, n,
                   std::memory_order_release, std::memory_order_relaxed));
    }
};
```

---

### Q73. What is the ABA problem? How is it solved?
**Answer:** In CAS-based lock-free algorithms, a thread reads value A, gets preempted, another thread changes it to B then back to A. The first thread's CAS succeeds, but the state has changed in between — leading to bugs.

**Solutions:**
- **Tagged pointers** — pair the pointer with a version counter.
- **Hazard pointers** — defer reclamation while a pointer is "hazardous."
- **Epoch-based reclamation (EBR)** — defer freeing until no thread is in a critical section.
- Double-word CAS (if hardware supports it).

---

### Q74. What is branch prediction? How does it affect performance?
**Answer:** Modern CPUs speculatively execute instructions along predicted branch paths. A **branch misprediction** causes a pipeline flush, costing ~10-20 cycles.

**Implications:**
- Avoid unpredictable branches in hot loops.
- Use **branchless code** (bit tricks, conditional moves) for predictable performance.
- Sort data before processing if it improves branch predictability.

```cpp
// Branchful — slow if data is random
int sum = 0;
for (int x : data)
    if (x > threshold) sum += x;

// Branchless — constant time regardless of data
for (int x : data)
    sum += (x > threshold) ? x : 0;  // compiler may use cmov
```

---

### Q75. What is SIMD and how is it used in C++?
**Answer:** SIMD (Single Instruction, Multiple Data) performs the same operation on multiple data elements simultaneously using wide CPU registers (SSE: 128-bit, AVX: 256/512-bit).

**Ways to use SIMD in C++:**
1. **Compiler auto-vectorization** — write clean loops, compiler vectorizes.
2. **Pragmas** — `#pragma omp simd`, `__attribute__((vectorize))`.
3. **Intrinsics** — `<immintrin.h>` for explicit SSE/AVX intrinsics.
4. **std::simd** (C++26) — portable SIMD wrapper.

```cpp
#include <immintrin.h>
// Add 8 floats at once using AVX
void add_avx(const float* a, const float* b, float* out) {
    __m256 va = _mm256_loadu_ps(a);
    __m256 vb = _mm256_loadu_ps(b);
    __m256 vc = _mm256_add_ps(va, vb);
    _mm256_storeu_ps(out, vc);
}
```

---

### Q76. What is the difference between `volatile` and `std::atomic`?
| Feature | `volatile` | `std::atomic` |
|---|---|---|
| Purpose | Prevent compiler optimizations (hardware registers, MMIO) | Thread-safe atomic operations |
| Visibility across threads | Not guaranteed | Guaranteed (memory barriers) |
| Atomicity | Not guaranteed | Guaranteed |
| Use case | Embedded/hardware register access | Multithreaded synchronization |
| C++ standard | Inherited from C | C++11+ |

**Key:** `volatile` is **not** for multithreading. Use `std::atomic` for inter-thread communication.

---

### Q77. What is the pImpl idiom (Pointer to Implementation)?
**Answer:** pImpl (Cheshire Cat technique) hides implementation details by keeping only a forward-declared pointer in the header, moving the implementation to the .cpp file.

**Benefits:**
- Reduces compilation dependencies (faster builds).
- Hides private members from the header.
- Stable ABI.

```cpp
// widget.h
class Widget {
public:
    Widget();
    ~Widget();
    void doSomething();
private:
    class Impl;
    std::unique_ptr<Impl> pImpl;
};

// widget.cpp
class Widget::Impl {
    // all private members here
};
Widget::Widget() : pImpl(std::make_unique<Impl>()) {}
Widget::~Widget() = default;  // must be in .cpp where Impl is complete
```

---

### Q78. What is CRTP (Curiously Recurring Template Pattern)?
**Answer:** CRTP is a C++ idiom where a class derives from a template instantiation of itself, enabling **static polymorphism** (compile-time dispatch, no vtable overhead).

```cpp
template <typename Derived>
class Base {
public:
    void interface() {
        static_cast<Derived*>(this)->implementation();
    }
    void defaultImpl() { /* common code */ }
};

class Concrete : public Base<Concrete> {
public:
    void implementation() { /* specific code */ }
};

// Usage: no virtual call overhead
Concrete c;
c.interface();  // calls Concrete::implementation directly
```

**Use cases:** Static interfaces, mixins, compile-time policy-based design.

---

### Q79. What is type erasure? How is it implemented?
**Answer:** Type erasure is a technique to store objects of different types behind a uniform interface, hiding the concrete type at runtime (like `std::function`, `std::any`).

```cpp
// Simplified std::function-like type erasure
class AnyCallable {
    struct Concept {
        virtual ~Concept() = default;
        virtual void call() = 0;
    };
    template <typename F>
    struct Model : Concept {
        F func;
        Model(F f) : func(std::move(f)) {}
        void call() override { func(); }
    };
    std::unique_ptr<Concept> impl;
public:
    template <typename F>
    AnyCallable(F f) : impl(std::make_unique<Model<F>>(std::move(f))) {}
    void operator()() { impl->call(); }
};

// Usage
AnyCallable f = [] { std::cout << "Hello"; };
f();
```

---

### Q80. What is SFINAE? How does it differ from `if constexpr` and concepts?
**Answer:** SFINAE (Substitution Failure Is Not An Error) allows template overload resolution to silently discard specializations where substitution fails.

```cpp
// SFINAE (pre-C++17)
template <typename T,
          typename = std::enable_if_t<std::is_integral_v<T>>>
void process(T x) { /* integral version */ }

// if constexpr (C++17) — cleaner
template <typename T>
void process(T x) {
    if constexpr (std::is_integral_v<T>) {
        // integral path
    } else {
        // other path
    }
}

// Concepts (C++20) — cleanest
template <typename T>
requires std::integral<T>
void process(T x) { /* integral version */ }
```

| Approach | Era | Readability | Error messages |
|---|---|---|---|
| SFINAE | C++11 | Poor | Terrible |
| `if constexpr` | C++17 | Good | N/A (runtime-like) |
| Concepts | C++20 | Excellent | Excellent |

---

### Q81. What are C++20 concepts? Give an example.
**Answer:** Concepts are compile-time predicates that constrain template parameters, providing better error messages and self-documenting code.

```cpp
// Define a concept
template <typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;

// Use as constraint
template <Numeric T>
T add(T a, T b) { return a + b; }

// Abbreviated function template
void process(std::integral auto x) { /* ... */ }

// Requires clause with multiple constraints
template <typename T>
requires std::movable<T> && std::copyable<T>
void transfer(T obj) { /* ... */ }
```

---

### Q82. What is perfect forwarding? How does `std::forward` work?
**Answer:** Perfect forwarding allows a function template to forward arguments to another function while preserving their value category (lvalue/rvalue).

```cpp
template <typename T>
void wrapper(T&& arg) {
    target(std::forward<T>(arg));  // preserves lvalue/rvalue-ness
}

// T&& is a "forwarding reference" (universal reference) in deduced context
// std::forward<T> casts arg to T&& (rvalue if T is not an lvalue ref, else lvalue)
```

**Key distinction:**
- `T&&` in template deduction = **forwarding reference** (binds to both lvalues and rvalues).
- `T&&` in non-deduced context = **rvalue reference** (only binds to rvalues).

---

### Q83. What is the difference between `std::move` and `std::forward`?
| `std::move` | `std::forward` |
|---|---|
| Unconditionally casts to rvalue | Conditionally casts to rvalue |
| Used when you **know** you want to move | Used when you want to **preserve** the original value category |
| `static_cast<T&&>(x)` | `static_cast<T&&>(x)` (but T is deduced) |
| Use case: taking ownership | Use case: perfect forwarding |

---

### Q84. What is the difference between `std::variant`, `std::any`, and `std::optional`?
| Type | Description | Header |
|---|---|---|
| `std::variant<T1, T2, ...>` | Type-safe union; holds one of specified types | `<variant>` |
| `std::any` | Holds any type (type-erased) | `<any>` |
| `std::optional<T>` | May or may not hold a value of type T | `<optional>` |

```cpp
std::variant<int, double, std::string> v = 42;
v = 3.14;
std::visit([](auto&& x) { std::cout << x; }, v);

std::any a = 42;
a = std::string("hello");

std::optional<int> findEven(int x) {
    if (x % 2 == 0) return x;
    return std::nullopt;
}
```

---

### Q85. What is the difference between `std::shared_ptr`'s control block and reference counting?
**Answer:** A `shared_ptr` internally uses a **control block** that contains:
1. **Strong reference count** — number of `shared_ptr`s sharing ownership.
2. **Weak reference count** — number of `weak_ptr`s observing.
3. **Custom deleter** and **allocator** (if provided).

When the strong count reaches 0, the managed object is destroyed. When both counts reach 0, the control block itself is freed.

**Important:** The control block is created **once** (on first `make_shared` or construction from raw pointer). Creating a `shared_ptr` from the same raw pointer twice creates **two** control blocks → double free!

```cpp
int* raw = new int(42);
std::shared_ptr<int> p1(raw);
std::shared_ptr<int> p2(raw);  // BUG: two control blocks, double delete!

// Correct:
auto p1 = std::make_shared<int>(42);
auto p2 = p1;  // shares control block
```

---

### Q86. How does `std::make_shared` differ from `std::shared_ptr(new T)`?
| Feature | `make_shared` | `shared_ptr(new T)` |
|---|---|---|
| Allocations | 1 (object + control block together) | 2 (separate) |
| Cache locality | Better (co-located) | Worse |
| Exception safety | Safe | Can leak if in same expression as another evaluation |
| Custom deleter | Not supported | Supported |
| Weak_ptr keeps object memory alive | Yes (control block + object co-located) | No (object freed when strong count hits 0) |

---

### Q87. What is the difference between `std::launch::async` and `std::launch::deferred`?
- `std::launch::async` — runs the task on a **new thread** immediately.
- `std::launch::deferred` — task is **not started** until `future::get()` or `future::wait()` is called, and then runs on the **calling thread** (lazy evaluation).
- Default (`std::launch::async | std::launch::deferred`) — implementation decides.

```cpp
auto f1 = std::async(std::launch::async, [] { /* runs on new thread */ });
auto f2 = std::async(std::launch::deferred, [] { /* runs on calling thread when get() */ });
```

---

### Q88. What is a memory pool? Why is it used in HFT?
**Answer:** A memory pool pre-allocates a large block of memory and hands out fixed-size chunks, avoiding per-allocation `malloc`/`new` overhead.

**Benefits for HFT:**
- O(1) allocation/deallocation (no heap traversal).
- No fragmentation.
- Cache-friendly (contiguous memory).
- Deterministic allocation time (no OS calls).

```cpp
template <typename T, size_t N>
class MemoryPool {
    alignas(T) unsigned char buffer[N * sizeof(T)];
    std::array<T*, N> freeList;
    size_t freeIndex = N;
public:
    MemoryPool() {
        for (size_t i = 0; i < N; ++i)
            freeList[i] = reinterpret_cast<T*>(buffer + i * sizeof(T));
    }
    T* allocate() { return freeList[--freeIndex]; }
    void deallocate(T* p) { freeList[freeIndex++] = p; }
};
```

---

### Q89. What is the difference between `epoll` and `select`/`poll`? (Systems knowledge for HFT)
| Feature | `select` | `poll` | `epoll` |
|---|---|---|---|
| Max FDs | FD_SETSIZE (1024) | Unlimited | Unlimited |
| Efficiency | O(n) scan | O(n) scan | O(1) for active events |
| Event model | Level-triggered | Level-triggered | Level + Edge triggered |
| Kernel state | Rebuilt each call | Rebuilt each call | Persistent in kernel |
| Platform | POSIX | POSIX | Linux only |

**HFT implication:** `epoll` with edge-triggered mode is preferred for minimal latency in network I/O.

---

### Q90. What is cache line alignment and `alignas`?
**Answer:** Aligning data to cache line boundaries (typically 64 bytes) prevents false sharing and improves cache utilization.

```cpp
struct alignas(64) CacheLineAligned {
    int data;
};  // sizeof = 64, padded to fill a cache line

// Prevent false sharing between threads
struct alignas(64) ThreadData {
    std::atomic<int> counter{0};
};
```

---

### Q91. What is the difference between `noexcept` and `throw()`?
- `throw()` — Deprecated in C++11, removed in C++20. Previously meant "does not throw."
- `noexcept` (C++11) — Modern equivalent. `noexcept(true)` or just `noexcept` means the function does not throw. `noexcept(false)` means it may throw.
- `noexcept(expr)` — conditional: noexcept if `expr` is noexcept.

```cpp
void f() noexcept;           // does not throw
void g() noexcept(false);   // may throw
template <typename T>
void h(T x) noexcept(noexcept(T::~T()));  // noexcept if T's dtor is
```

**Benefits:** The compiler can omit exception handling code, improving performance. Move constructors should be `noexcept` for `std::vector` to use moves instead of copies during reallocation.

---

### Q92. What is the difference between `constexpr` and `const`?
| Feature | `const` | `constexpr` |
|---|---|---|
| Meaning | Read-only (runtime or compile-time) | Evaluated at compile-time |
| Context | Can be runtime | Must be compile-time evaluable |
| Functions | N/A (member function = non-virtual) | Function evaluable at compile-time |
| C++ version | All | C++11 (improved in C++14/17/20) |

```cpp
const int x = getValue();       // runtime, read-only
constexpr int y = 42;            // compile-time constant

constexpr int factorial(int n) {
    return n <= 1 ? 1 : n * factorial(n - 1);
}
constexpr int f5 = factorial(5);  // 120, computed at compile time
```

---

### Q93. What is the difference between `static_cast` and `dynamic_cast` for downcasting?
- `static_cast` — compile-time, **no runtime check**. Fast but unsafe if the object is not actually the target type. UB on invalid cast.
- `dynamic_cast` — runtime check using RTTI. Returns `nullptr` (for pointers) or throws `std::bad_cast` (for references) on failure. Requires at least one virtual function (polymorphic type). Slower.

```cpp
Base* b = new Derived();
Derived* d1 = static_cast<Derived*>(b);   // fast, no check
Derived* d2 = dynamic_cast<Derived*>(b);  // safe, returns nullptr if not Derived
```

**HFT note:** `dynamic_cast` has runtime overhead; prefer `static_cast` when you can guarantee the type, or use visitor pattern / CRTP.

---

### Q94. What is the cost of virtual function calls vs. regular calls?
| Aspect | Regular call | Virtual call |
|---|---|---|
| Dispatch | Compile-time (direct) | Runtime (via vtable) |
| Indirection | None | 1 (vptr → vtable → function) |
| Inlining | Yes (compiler can inline) | Usually no (devirtualization possible but limited) |
| Cache impact | None | Possible vtable cache miss |
| Branch prediction | N/A | Indirect branch (harder to predict) |

**HFT mitigation:**
- Use CRTP for static polymorphism.
- Use `final` to enable devirtualization.
- Use function pointers or `std::function` with care.
- Consider policy-based design / templates.

---

### Q95. What is the difference between `std::coroutine` (C++20) and `std::thread`?
| Feature | `std::thread` | Coroutines (C++20) |
|---|---|---|
| Scheduling | OS preemptive | Cooperative (user-space) |
| Stack | Large (MB) | Small (can be stackless) |
| Context switch | OS-level (~1-10µs) | User-space (~ns) |
| Concurrency | True parallelism | Concurrency (may be single-threaded) |
| Use case | CPU-bound parallel work | I/O-bound, async, generators |

```cpp
// C++20 coroutine generator
#include <coroutine>
generator<int> count_up(int n) {
    for (int i = 0; i < n; ++i)
        co_yield i;
}
```

**HFT relevance:** Coroutines enable efficient async I/O without thread overhead, useful for handling many connections with minimal latency.

---

### Q96. What is the difference between `std::pmr::polymorphic_allocator` and standard allocators?
**Answer:** `std::pmr` (polymorphic memory resource) provides runtime-polymorphic allocators via type erasure, allowing containers to share memory resources without changing the container type.

```cpp
#include <memory_resource>
// Use a monotonic buffer (no deallocation, very fast for HFT)
std::pmr::monotonic_buffer_resource mbr(buffer, sizeof(buffer));
std::pmr::polymorphic_allocator<int> alloc(&mbr);
std::pmr::vector<int> v{alloc};
v.push_back(42);  // allocates from the monotonic buffer
```

**Benefits:** No template changes needed to switch allocators; can use arena/monotonic/pool allocators at runtime.

---

### Q97. What is the difference between `std::launder` and normal pointer use?
**Answer:** `std::launder` (C++17) tells the compiler that an object may have been placed at a given address (e.g., via placement new), preventing undefined behavior from the compiler assuming the old object is still there.

```cpp
alignas(int) unsigned char buf[sizeof(int)];
new (buf) int(42);
int* p = std::launder(reinterpret_cast<int*>(buf));
// Without launder, the compiler might assume buf doesn't point to an int
```

---

### Q98. What is the difference between `std::byte` and `char`/`unsigned char`?
| Feature | `char` / `unsigned char` | `std::byte` |
|---|---|---|
| Purpose | Character or small integer | Raw memory (byte) |
| Arithmetic | Allowed | Not allowed (only bitwise) |
| Type safety | Low (implicit conversions) | High (no implicit int conversion) |
| Introduced | C | C++17 |

```cpp
std::byte b{0xFF};
b |= std::byte{0x0F};  // OK
// b + 1;  // ERROR — no arithmetic, prevents bugs
```

---

### Q99. What is the difference between `std::span` and `std::vector`? (C++20)
| Feature | `std::vector` | `std::span` |
|---|---|---|
| Ownership | Owns data | Non-owning view |
| Size | Dynamic | Fixed (at construction) |
| Copy | Deep copy | Shallow (just pointer + size) |
| Overhead | 3 pointers (data, size, capacity) | 1 pointer + size |
| Use case | Owning container | Passing array-like data without copying |

```cpp
void process(std::span<int> data) {  // accepts vector, array, C-array
    for (int& x : data) x *= 2;
}

int arr[] = {1, 2, 3};
std::vector<int> v = {4, 5, 6};
process(arr);   // OK
process(v);     // OK
```

---

### Q100. What are the key performance optimization techniques used in HFT C++ code?
1. **Cache-friendly data structures** — SoA, contiguous arrays, avoid pointer chasing.
2. **Lock-free data structures** — atomics, CAS, avoid mutex contention.
3. **Memory pools / custom allocators** — pre-allocated, fixed-size, no `new`/`delete` in hot path.
4. **SIMD vectorization** — AVX2/AVX-512 intrinsics or auto-vectorization.
5. **Branch reduction** — branchless code, lookup tables, `cmov`.
6. **Template metaprogramming / CRTP** — compile-time dispatch, no vtable.
7. **`constexpr` / `consteval`** — move computation to compile time.
8. **CPU pinning / NUMA awareness** — `pthread_setaffinity_np`, avoid cross-NUMA access.
9. **Huge pages** — reduce TLB misses (`madvise` with `MADV_HUGEPAGE`).
10. **Prevent false sharing** — `alignas(64)` for per-thread data.
11. **Avoid dynamic dispatch** — `final`, CRTP, or static polymorphism.
12. **Inlining & LTO** — `-O3`, `-flto`, `__attribute__((always_inline))`.
13. **Custom networking** — kernel bypass (DPDK, Solarflare OpenOnload), `SO_REUSEPORT`.
14. **Warm-up** — pre-touch pages, pre-fault, avoid first-access page faults.
15. **Avoid heap allocation in hot path** — object pools, stack allocation, `reserve()`.

---

## 📌 Quick Reference: Advanced C++ Concepts

| Concept | Keyword/Feature |
|---|---|
| Static polymorphism | CRTP, templates |
| Type erasure | `std::function`, `std::any`, custom |
| Compile-time constraints | Concepts (C++20), SFINAE, `if constexpr` |
| Perfect forwarding | `std::forward`, forwarding references (`T&&`) |
| Move semantics | `std::move`, rvalue references, `noexcept` move ctor |
| Lock-free programming | `std::atomic`, CAS, memory ordering |
| Cache optimization | `alignas`, SoA, contiguous containers |
| SIMD | Intrinsics, `#pragma omp simd`, auto-vectorization |
| Coroutines | `co_await`, `co_yield`, `co_return` (C++20) |
| Memory resources | `std::pmr`, monotonic buffer, pool allocator |
| Zero-overhead abstractions | Templates, `constexpr`, inline, CRTP |

---

*Good luck with your interview! 🚀*


