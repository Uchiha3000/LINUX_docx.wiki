# VIEWS

## What is a View?

**Ans:** A view is a virtual table that stores our output, which logically depends on our requirements. 
 
For example, we have a table named emp, which has fields or columns named empno, ename, job, mgr, hiredate, salary, comm, and deptno. We can make a view called emp_v which takes the empno, ename, and job columns from the emp table. We are taking the output of the emp table and using it to make a view. 

## What is the purpose of using views?

**Ans:** Suppose I am a DBA, I need to work on the whole table. But a person from the accounts department, he/she doesn't need the whole table. He will be content with the columns ename, empno, job, salary and commission. So as a DBA we create a view with these columns. 

## How many types of view are there?

**Ans:** There are two types of views:-

1. Normal view- If a person makes changes in the base table, then the changes will be visible in the view. Plus, if changes are made in the view then the changes will be shown in the base table too. It is logical. All load falls on the table not on the view.

1. Materialized view- If a person makes changes in the base table, then the changes will be shown in the materialized view. But no changes can be made in the materialized view. No DDL, and DML are allowed; only DQL statements are allowed (only select queries are allowed). It has a physical structure like a table, where data or output from the table is stored. It is like an independent table; that is why no updates or changes are allowed here.

## Why is the materialized view not updated automatically when the base table is updated?

**Ans:** It is because the materialized view creates a structure of its own, like a table, unlike a normal view, which is logical. In this structure, the data is stored, so this structure has no connection to the structure of the table; hence, no load of the table is affecting the view. The only load affecting the materialized view is its own load. 

## What are the ways of creating a materialized view?

**Ans:** 

**Refresh:** In this way, the changes that are made in the table are not immediately updated in the materialized view. To make the changes in the base table visible in the view, we have to run a refresh script; this will update the changes made in the table at that moment. The changes made in the base table after this script is fired will not be visible in the view, but the changes made in the table before the script will be present in the view after the script is fired.

**Instant Refresh:** The changes made in the base table will be immediately visible in the view.

If we create a materialized view without immediate refresh, then we can use this view for reporting purposes. For example, a report card contains our marks; these marks cannot be changed. Like this, if our manager wants to check the status of a table. But we cannot generate a report of the table because in a DB many users are making changes to the table every moment. So we create a materialized view of the table, without instant refresh, so when we refresh the view at 8 am in the morning, the changes that are made in the table before 8 am will be updated in the view. So now we can give a report of the materialized view to our manager.

## How to make a normal view?

**Ans:** 

Step 1: We will make a view using a user we created. So lets create a user named scott and give it create view privilege.

code:
```
grant create view to scott;
```

<img width="330" height="100" alt="image" src="https://github.com/user-attachments/assets/0a0269a6-8e38-4653-9654-2d02b2fa9a53" />

Step 2: Now let's login as scott user and make a view from emp table.

code:
```
conn scott/oracle
```

code:
```
create view emp_v as select empno, ename, sal from emp;
```

<img width="718" height="142" alt="image" src="https://github.com/user-attachments/assets/098f98b1-6b5e-4d25-826c-eb5804dc82d4" />

Step 3: Now let's check out if the view has been created or not.

code:
```
select * from emp_v;
```

<img width="452" height="475" alt="image" src="https://github.com/user-attachments/assets/3fc12dab-832d-492e-91ba-0cb90df02ec3" />


## Make changes in the normal view and see if the changes are reflected on the table it was created from i.e. emp table.

Step 1: Make changes in the emp_v normal view.

code:
```
select * from emp;
```

<img width="827" height="440" alt="image" src="https://github.com/user-attachments/assets/6ccb8e9d-9701-474d-bdfb-8023ffb3801c" />

code:
```
update emp_v set ename='SMITH1' where EMPNO=7369;
```

code:
```
commit;
```

<img width="542" height="96" alt="image" src="https://github.com/user-attachments/assets/230aee10-2668-4884-8d58-a794b3488baf" />

<img width="238" height="100" alt="image" src="https://github.com/user-attachments/assets/413dab28-d172-41d0-9913-f2225fe2f097" />

Step 2: Now check the emp table and emp_v view.

code:
```
select * from emp;
```

code:
```
select * from emp_v;
```

<img width="553" height="468" alt="Screenshot 2026-07-27 235514" src="https://github.com/user-attachments/assets/bb0fb0dd-6e1e-4f84-90dd-b99fcfe47580" />

<img width="912" height="452" alt="image" src="https://github.com/user-attachments/assets/953ead85-6d8f-4aab-8465-a9706bd87544" />

## How to check which query output was used to create emp_v view?

Step 1: We can check it using the view dba_views. So lets check it's description.

code:
```
desc dba_views
```

Step 2: Now let's set the columns and check.

code:
```
col owner for a20
col view_name for a20
col text for a50
set line 200
```

code:
```
select owner, view_name, text from dba_views where view_name like 'EMP_V';
```

<img width="335" height="57" alt="image" src="https://github.com/user-attachments/assets/7f74e1d9-2cbf-427b-9f4e-8c38adb8b62b" />

<img width="237" height="55" alt="image" src="https://github.com/user-attachments/assets/f470d27e-8a7f-454a-a42b-e291f41c5bf9" />

<img width="735" height="145" alt="image" src="https://github.com/user-attachments/assets/44f01223-6b70-47b4-abd7-6b615cf4c93b" />

## How to update a normal view after some changes are made in the base table?

**Ans:**

Step 1: Lets update the ename column of the emp base table.

code:
```
desc emp;
```

code:
```
alter table emp modify ename varchar(20);
```

<img width="1637" height="627" alt="image" src="https://github.com/user-attachments/assets/49c05a40-7460-4b01-bf60-69a804625eaf" />

Step 2: Since we updated the base table, our normal view has become invalid. So lets check it from sysdba.

code:
```
conn / as sysdba
```

Now let's check the view status.

code:
```
select owner, object_name, status from dba_objects where status like 'INVALID';
```

<img width="806" height="142" alt="image" src="https://github.com/user-attachments/assets/94a13111-67f4-44e2-afd5-e14b4ac290c1" />

Step 3: Now run the utlrp script to turn the invalid to valid.

code:
```
@?/rdbms/admin/utlrp.sql
```

<img width="925" height="807" alt="image" src="https://github.com/user-attachments/assets/cb6c7a92-0512-43f2-8345-a4d65fa736d9" />

<img width="802" height="792" alt="image" src="https://github.com/user-attachments/assets/6e14e5b2-9916-4d42-a2ee-9ea61739e68c" />

Step 4: Now check it.

code:
```
select owner, object_name, status from dba_objects where object_name='EMP_V';
```

<img width="853" height="167" alt="image" src="https://github.com/user-attachments/assets/60bac20a-65d9-4ac7-b1b5-80f836ee82bd" />

## How to create a materialized view?

**Step 1:**

