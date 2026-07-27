# VIEWS

## What is a View?

**Ans:** A view is a virtual table that stores our output, which logically depends on our requirements. It is logical.
 
For example, we have a table named emp, which has fields or columns named empno, ename, job, mgr, hiredate, salary, comm, and deptno. We can make a view called emp_v which takes the empno, ename, and job columns from the emp table. We are taking the output of the emp table and using it to make a view. 

## What is the purpose of using views?

**Ans:** Suppose I am a DBA, 

## How many types of view are there?

**Ans:** There are two types of views:-

1. Normal view- If a person makes changes in the base table, then the changes will be visible in the view. Plus, if changes are made in the view then the changes will be shown in the base table too.

1. Materialized view- If a person makes changes in the base table then the changes will be shown in the materialized view. But no changes can be made in the materialized view.
