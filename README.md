# SQL Practice Guide --- MySQL & PostgreSQL

This repository documents my ongoing journey of improving my SQL skills
through practical, hands-on learning. I am strengthening my
understanding of SQL from the fundamentals to more advanced database
concepts by writing, running, testing, and refining queries in **MySQL**
and **PostgreSQL**.

Rather than focusing only on theory, I use this repository to practise
SQL statements, understand how queries work, compare the two database
systems, and build confidence in solving database problems
independently.

## About This Repository

The repository contains practical SQL code organised by topic. The code
includes topic headings, comments, and brief explanations or
instructions alongside queries wherever useful, making it easier to
follow the purpose of each example.

I am also building this repository as a useful reference for other
learners who are beginning SQL or revising database concepts.

## Databases I Practise

-   **MySQL** --- practising SQL queries and relational database
    concepts using MySQL.
-   **PostgreSQL** --- practising the same core concepts and exploring
    PostgreSQL features and syntax.

Working with both databases helps me understand standard SQL concepts as
well as differences in syntax and database-specific functionality.

## Topics Covered

The practice file is organised around SQL concepts, including:

### SQL Fundamentals

-   Database and table basics
-   Data types
-   Creating and altering tables
-   Inserting, updating, and deleting records
-   Selecting and filtering data
-   Sorting and limiting query results
-   SQL operators and conditions
-   Constraints and keys

### Querying and Working with Data

-   Aggregate functions
-   `GROUP BY` and `HAVING`
-   Joins and relationships between tables
-   Subqueries
-   Common Table Expressions (CTEs)
-   Recursive CTEs
-   Views
-   Set operations

### Advanced SQL

-   Window functions
-   Indexes and query performance
-   Query plans and `EXPLAIN`
-   Transactions and ACID properties
-   Stored procedures and functions
-   Triggers
-   Pagination
-   Common table and data-modelling patterns

### Database Design and Application Concepts

-   Primary and foreign keys
-   Normalisation and relational design
-   Data integrity
-   Prepared statements and parameterised queries
-   SQL injection awareness
-   JSON data handling
-   Full-text search
-   Roles and permissions
-   Database structures for application data

### PostgreSQL and MySQL Practice

-   Comparing equivalent queries
-   Understanding syntax differences
-   Practising database-specific features
-   Exploring PostgreSQL JSON/JSONB and extensions
-   Understanding when a feature or query behaves differently between
    databases

## Practical Learning Approach

My learning approach is based on practising each concept:

1.  Understand the purpose of a SQL concept.
2.  Read the topic heading and comments in the practice code.
3.  Execute the query in the relevant database.
4.  Observe the output and understand how the query changes the data.
5.  Modify the query and test different conditions.
6.  Practise the concept again in the other database where applicable.
7.  Revisit the query and try to write it independently.

The examples are intended to support experimentation and learning.
Queries may need small adjustments depending on the database version,
schema, or SQL client being used.

## Learning Resources for Beginners

This repository is intended to be useful to beginners as well as a
record of my own practice. The topic headings, comments, explanations,
and query examples help connect SQL concepts with executable code.

The practice material is useful for:

-   Understanding SQL concepts through examples.
-   Seeing how SQL statements are structured.
-   Practising queries instead of only reading theory.
-   Clarifying the purpose of clauses and operators through comments.
-   Comparing MySQL and PostgreSQL syntax.
-   Revising important database concepts.
-   Building confidence with query-writing exercises.
-   Preparing for SQL and database-related technical interviews.

## SQL Interview Preparation

Practical SQL knowledge is important for technical interviews and
backend development. This repository supports my preparation through
query-writing practice and revision of concepts commonly used in
database discussions.

Areas I am practising include:

-   Filtering, sorting, and grouping records.
-   Joins and finding related data across tables.
-   Aggregate functions and conditional queries.
-   Subqueries, CTEs, and window functions.
-   Keys, constraints, and database relationships.
-   Indexing and query optimisation fundamentals.
-   Transactions and data consistency.
-   Database design and normalisation.
-   Writing clear and efficient SQL queries.

## MySQL and PostgreSQL

Both databases support relational SQL, but some syntax and features
differ. Practising both helps me recognise those differences instead of
assuming every query works identically in each system.

Examples of areas where differences can appear include:

  ---------------------------------------------------------------------------------
  Concept                 MySQL                       PostgreSQL
  ----------------------- --------------------------- -----------------------------
  Auto-generated          `AUTO_INCREMENT`            `GENERATED AS IDENTITY`
  identifiers                                         

  String concatenation    `CONCAT()`                  `CONCAT()` or `||`

  Case-insensitive        Often depends on collation  `ILIKE`
  pattern matching        and comparison behaviour    

  JSON support            `JSON`                      `JSON` and `JSONB`

  Upsert syntax           `ON DUPLICATE KEY UPDATE`   `ON CONFLICT ... DO UPDATE`

  Full outer join         No direct `FULL OUTER JOIN` `FULL OUTER JOIN`
                          syntax in common MySQL      
                          versions                    

  Returning changed rows  Support depends on          `RETURNING` is supported by
                          statement and version       relevant data-modification
                                                      statements
  ---------------------------------------------------------------------------------

The exact syntax and availability of features can depend on the database
version.

## Repository Structure

``` text
sql-practice-guide/
│
├── README.md
└── sql_practice.sql
```

## Learning Progress

This repository represents an ongoing learning process. I continue to
practise, review earlier queries, and add to my understanding as I work
through SQL concepts.

-   [x] Started hands-on SQL practice.
-   [x] Practising SQL with MySQL and PostgreSQL.
-   [x] Organised practical queries by topic.
-   [ ] Continue strengthening SQL fundamentals.
-   [ ] Practise joins, subqueries, and CTEs independently.
-   [ ] Improve confidence with window functions.
-   [ ] Practise indexing and query optimisation.
-   [ ] Strengthen database design and transaction concepts.
-   [ ] Continue solving SQL interview-style problems.
-   [ ] Add more practical examples as I learn.

## Goal

My goal is to build strong SQL fundamentals, progress towards
intermediate and advanced database concepts, and become confident
writing and understanding SQL queries through consistent practical work
with MySQL and PostgreSQL.

This repository is a record of that progress and a shared learning
resource for anyone who wants to practise SQL.
