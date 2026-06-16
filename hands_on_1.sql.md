# hands_on_1.sql
TASK 1( CRUD)
CREATE DATABASE college_db;
USE college_db;
CREATE TABLE departments (
    dept_id INT PRIMARY KEY AUTO_INCREMENT,
    dept_name VARCHAR(50) NOT NULL UNIQUE
);
CREATE TABLE students (
    student_id INT PRIMARY KEY AUTO_INCREMENT,
    student_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES departments(dept_id)
);
CREATE TABLE courses (
    course_id INT PRIMARY KEY AUTO_INCREMENT,
    course_name VARCHAR(50) NOT NULL,
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES departments(dept_id)
);
CREATE TABLE enrollments (
    student_id INT,
    course_id INT,
    enrollment_date DATE NOT NULL,
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
CREATE TABLE professors (
    professor_id INT PRIMARY KEY AUTO_INCREMENT,
    professor_name VARCHAR(50) NOT NULL,
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES departments(dept_id)
);
INSERT INTO departments (dept_name)
VALUES ('CSE'), ('IT'), ('ECE');
INSERT INTO students (student_name,email,dept_id)
VALUES ('Ravi','ravi@gmail.com',1);
INSERT INTO courses (course_name,dept_id)
VALUES ('DBMS',1);
INSERT INTO enrollments
VALUES (1,1,'2026-06-16');
INSERT INTO professors (professor_name,dept_id)
VALUES ('Arun',1);

TASK 2( VERIFY NORMALIZATION)

-- 1NF (First Normal Form)
-- Each column contains atomic (single) values.
-- Example:
-- student_name stores one name only.
-- email stores one email only.
-- No multiple values in one field.
-- Hence, schema satisfies 1NF.

-- 2NF (Second Normal Form)
-- All non-key attributes must depend on the whole primary key.
-- In enrollments table:
-- Primary key = (student_id, course_id)
-- enrollment_date depends on both student_id and course_id.
-- No partial dependency.
-- Hence, schema satisfies 2NF.

-- 3NF (Third Normal Form)
-- No transitive dependency should exist.
-- Example:
-- student_id -> dept_id
-- dept_id -> dept_name
-- If dept_name were stored in students table, it would violate 3NF.
-- Since dept_name is stored separately in departments table,
-- there is no transitive dependency.
-- Hence, schema satisfies 3NF.
USE college_db;

-- 1NF:
-- Every column contains atomic values.

-- 2NF:
-- In enrollments table, enrollment_date depends on full primary key.

-- 3NF:
-- dept_name is stored in departments table to avoid transitive dependency.
