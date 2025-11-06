# Week-12-Lab-Activity---First-Steps-with-SQL-on-Amazon-RDS
using sql on aws

Overview
You will:

Launch an RDS MySQL database (free-tier friendly settings)

Connect to it using a simple console tool

Create a database and tables

Insert, query, sort, filter, update, and delete data

Run a simple JOIN and an aggregate (COUNT/GROUP BY)

Clean up

Prerequisites
AWS account with permission for RDS, VPC, Secrets Manager (for Query Editor v2), and IAM.

Region: any with RDS (e.g., us-east-1).

Use VSCode with a MySQL extension.

Part A — Create an RDS MySQL Instance (Free-Tier Friendly)
Console → RDS → Create database.

Method: Standard create

Engine: MySQL

Edition: MySQL Community

Version: Any current MySQL compatible with free tier

Templates: Sandbox

DB instance identifier: rds-sql-lab

Credentials:

Master username: admin

Master password: set your own (save it!)

Instance class: db.t3.micro (or free-tier db.t4g.micro if available)

Storage: 20GB gp2/gp3 (defaults OK)

Connectivity:

VPC: default

Public access: YES (not recommended for production)

Security group: Default (modify to allow port 3306).

Additional configuration:

Initial database name (optional): leave blank; we’ll create one with SQL.

Tags: Use:HR

Click Create database. Wait for Available.

If you plan to use RDS Query Editor v2, you don’t need public access or a client on your PC.

Part B — Connect Using RDS Query Editor v2 (Recommended)
In RDS console left nav → Query Editor.

Set up connection:

Add connection → Choose your instance rds-sql-lab.

If prompted, create a Secrets Manager secret for username/password.

Grant Query Editor required IAM permissions (the console guides you).

Once connected, choose your database (will be empty initially).

Alternative: Use Cloud9 (same VPC) and mysql CLI:

mysql -h <endpoint> -u admin -p
Part C — Learn SQL by Doing
Paste these step by step into the editor and run.

1) Create a database and use it
CREATE DATABASE college;
USE college;
2) Create two tables
-- Students table: each student appears once
CREATE TABLE students (
  student_id  VARCHAR(10) PRIMARY KEY,
  full_name   VARCHAR(100) NOT NULL,
  major       VARCHAR(100),
  start_year  INT
);

-- Enrollments table: one row per student per course
CREATE TABLE enrollments (
  student_id  VARCHAR(10) NOT NULL,
  course_code VARCHAR(20) NOT NULL,
  term        VARCHAR(20) NOT NULL,  -- e.g., '2025SP'
  grade       VARCHAR(2),            -- e.g., 'A', 'B+'
  PRIMARY KEY (student_id, course_code, term),
  FOREIGN KEY (student_id) REFERENCES students(student_id)
);
3) Insert sample data
INSERT INTO students (student_id, full_name, major, start_year) VALUES
('s001','Taylor Morgan','Cybersecurity',2024),
('s002','Avery Jordan','Cloud Computing',2024),
('s003','Riley Chen','Software Dev',2023);

INSERT INTO enrollments (student_id, course_code, term, grade) VALUES
('s001','ITCC-2200','2025SP','A'),
('s001','ITCS-1010','2025SP','A-'),
('s002','ITCS-1010','2025SP','B+'),
('s003','ITCS-1010','2025SP','B');
4) Basic SELECT (read all rows)

SELECT * FROM students;
SELECT * FROM enrollments;
File Upload Activity
5) Filter with WHERE
-- Only students in Cloud Computing
SELECT student_id, full_name
FROM students
WHERE major = 'Cloud Computing';

-- Enrollments for s001 only
SELECT course_code, term, grade
FROM enrollments
WHERE student_id = 's001';
6) Sort with ORDER BY
SELECT full_name, major, start_year
FROM students
ORDER BY start_year DESC, full_name ASC;
7) Update and Delete
-- Update a major
UPDATE students
SET major = 'Cloud + Security'
WHERE student_id = 's002';

-- Delete an enrollment row
DELETE FROM enrollments
WHERE student_id = 's003' AND course_code = 'ITCS-1010' AND term = '2025SP';
File Upload Activity
8) Create a "View"
-- View of each student’s course and grade
CREATE VIEW student_course_grades AS
SELECT s.full_name, e.course_code, e.term, e.grade
FROM students s
JOIN enrollments e
    ON s.student_id = e.student_id
ORDER BY s.full_name, e.course_code;
9) JOIN (combine tables)
-- Show each student’s course and grade
SELECT s.full_name, e.course_code, e.term, e.grade
FROM students s
JOIN enrollments e
  ON s.student_id = e.student_id
ORDER BY s.full_name, e.course_code;
10) Aggregate (COUNT/GROUP BY)
-- How many enrollments per course (in our data set)?
SELECT course_code, COUNT(*) AS num_enrolled
FROM enrollments
GROUP BY course_code
ORDER BY num_enrolled DESC;
11) Bonus: Find students without any enrollments (LEFT JOIN + NULL)
SELECT s.full_name
FROM students s
LEFT JOIN enrollments e
  ON s.student_id = e.student_id
WHERE e.student_id IS NULL;
File Upload Activity
Part D — Quick SQL Cheatsheet (used above)
Create database/table: CREATE DATABASE …; CREATE TABLE …;

Choose database: USE dbname;

Insert: INSERT INTO table (col1, col2) VALUES ('x','y');

Read: SELECT * FROM table;

Filter: … WHERE column = 'value';

Sort: … ORDER BY column ASC|DESC;

Update: UPDATE table SET column='value' WHERE …;

Delete: DELETE FROM table WHERE …;

Join: SELECT … FROM a JOIN b ON a.key=b.key;

Aggregate: SELECT x, COUNT(*) FROM … GROUP BY x;
