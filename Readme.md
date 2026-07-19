# SQL Week 2 Assignment

**Name:** Imani Michael  
**Date:** 17 July 2026  
**Database:** PostgreSQL

## Project Overview
This assignment builds a small school database called `greenwood_academy` and uses it to practice core SQL skills. The script starts by creating a schema, defining tables, inserting sample records, and then running queries to update, delete, filter, count, and classify data.

The database is organized around three main tables:

- `students` stores learner details such as name, gender, class, city, and date of birth.
- `subjects` stores the subjects taught in the school, including department, teacher, and credit hours.
- `exam_results` stores the marks each student achieved in each subject, along with the exam date and grade.

## What Each Section Does

### Section A: Building the Database
This section creates the foundation for the project.

- A schema named `greenwood_academy` is created so all objects stay grouped in one logical database space.
- The search path is set to that schema so PostgreSQL uses it automatically.
- The `students`, `subjects`, and `exam_results` tables are created with primary keys and basic column constraints.
- `ALTER TABLE` is used to practice changing table structure after creation:
	- `phone_number` is added to `students`.
	- `credits` in `subjects` is renamed to `credit_hours`.
	- `phone_number` is later removed from `students`.

### Section B: Filling the Database
This section loads sample records into the tables.

- Ten students are inserted into `students`.
- Ten subjects are inserted into `subjects`.
- Ten exam result records are inserted into `exam_results`.
- A `SELECT` check is then used to confirm the rows were added correctly.

### Section C: Modifying Data
This section shows how existing data can be corrected after insertion.

- Esther Akinyi's city is updated from Nakuru to Nairobi.
- One exam mark is corrected from 49 to 59.
- A cancelled exam result is deleted from the table.

### Section D: Filtering and Operators
This section focuses on retrieving specific records using SQL conditions.

- `WHERE` is used to find Form 4 students and Sciences subjects.
- Comparison operators are used to find marks greater than or equal to 70.
- Logical operators help combine conditions, such as students in Form 3 and living in Nairobi.
- `IN` and `NOT IN` are used for matching multiple values.
- `BETWEEN` is used for ranges, such as marks between 50 and 80 or exam dates within a given period.
- `LIKE` is used for pattern matching, such as names starting with A or E and subject names containing "Studies".

### Section E: COUNT
This section uses aggregate functions to summarize records.

- One query counts how many students are in Form 3.
- Another counts how many exam results have marks above a set threshold.

### Section F: CASE WHEN
This section converts raw values into readable labels.

- Exam marks are categorized into performance bands such as Fail, Pass, Merit, and Distinction.
- Students are classified as Junior or Senior based on their class level.

## Key SQL Concepts Practiced
- Schema creation and schema selection
- Table creation with constraints
- Altering table structure
- Inserting multiple rows at once
- Updating and deleting data
- Filtering with `WHERE`, `IN`, `LIKE`, `BETWEEN`, and logical operators
- Aggregation with `COUNT`
- Conditional logic with `CASE WHEN`

## Notes
The main goal of the script is to demonstrate how SQL can be used to build, maintain, and query a simple school database. It shows both the structure of the database and the reasoning behind each query.

Related article: https://dev.to/michael_imani/sql-beginner-project-build-a-greenwood-academy-database-project-with-postgresql-29fg



