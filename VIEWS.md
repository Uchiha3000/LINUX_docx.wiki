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

**Step 1:**  We will create a materialized view called v_student from a user called poco. So create the user and give it appropriate privilege.

code:
```
create user poco identified by oracle quota unlimited on users;
```

<img width="647" height="112" alt="image" src="https://github.com/user-attachments/assets/7ca945f2-02b6-4f39-a450-d09ab7014256" />

code:
```
grant create session to poco;
grant create table to poco;
grant create materialized view to poco;
```

<img width="465" height="162" alt="image" src="https://github.com/user-attachments/assets/ff27f069-f194-42d8-848c-2858a3c10da9" />

<img width="372" height="117" alt="image" src="https://github.com/user-attachments/assets/a942ea00-40e6-4e5c-b838-b78b3bb4dd37" />

**Step 2:** Now login as poco create a table called student and a view called v_student.

code:
```
conn poco/oracle
```

<img width="226" height="97" alt="image" src="https://github.com/user-attachments/assets/4195b70d-b324-4c52-b9af-bc26673ba8f8" />

code:
```
CREATE TABLE STUDENT (
    ROLL NUMBER(2) PRIMARY KEY,
    NAME VARCHAR2(20),
    LOC  VARCHAR2(20)
);
```

<img width="322" height="197" alt="image" src="https://github.com/user-attachments/assets/0f2bcd95-9e46-430e-8ee1-51967a5a0e23" />

code:
```
INSERT INTO STUDENT VALUES (1,'A','KOL');
INSERT INTO STUDENT VALUES (2,'B','KOL');
INSERT INTO STUDENT VALUES (3,'C','KOL');
INSERT INTO STUDENT VALUES (4,'D','KOL');
INSERT INTO STUDENT VALUES (5,'E','KOL');
INSERT INTO STUDENT VALUES (6,'F','KOL');
INSERT INTO STUDENT VALUES (7,'G','KOL');
INSERT INTO STUDENT VALUES (8,'H','KOL');
INSERT INTO STUDENT VALUES (9,'I','KOL');
INSERT INTO STUDENT VALUES (10,'J','KOL');
INSERT INTO STUDENT VALUES (11,'K','KOL');
INSERT INTO STUDENT VALUES (12,'L','KOL');
INSERT INTO STUDENT VALUES (13,'M','KOL');
INSERT INTO STUDENT VALUES (14,'N','KOL');
INSERT INTO STUDENT VALUES (15,'O','KOL');
INSERT INTO STUDENT VALUES (16,'P','KOL');
INSERT INTO STUDENT VALUES (17,'Q','KOL');
INSERT INTO STUDENT VALUES (18,'R','KOL');
INSERT INTO STUDENT VALUES (19,'S','KOL');
INSERT INTO STUDENT VALUES (20,'T','KOL');
```

<img width="575" height="407" alt="image" src="https://github.com/user-attachments/assets/64a4f09a-b81f-4e1b-8978-12d73ecb2466" />

code:
```
create materialized view v_student as select * from student;
```

<img width="593" height="142" alt="image" src="https://github.com/user-attachments/assets/3cde1a8b-9455-4555-a475-a41cf35a3107" />

Step 3: Now check if the view has been created or not.

code:
```
select * from tab;
```

code:
```
select * from v_student;
```

code:
```
select * from student;
```

<img width="453" height="172" alt="image" src="https://github.com/user-attachments/assets/1d701606-2d8f-4593-bcd7-b70b6c3858ba" />

<img width="543" height="547" alt="image" src="https://github.com/user-attachments/assets/7f400476-186f-43f1-8fe0-a283df19f377" />

<img width="645" height="568" alt="image" src="https://github.com/user-attachments/assets/34c0aa4a-0c85-4368-aea5-695e4126a2b0" />

Step 3: Now lets update the student table.

code:
```
update student set LOC='CHA' where roll=3;
```

code:
```
commit
```

<img width="437" height="91" alt="image" src="https://github.com/user-attachments/assets/4456e30f-142e-41eb-b636-8f6b59a5356d" />

<img width="302" height="90" alt="image" src="https://github.com/user-attachments/assets/26b46f08-e404-42ec-a13f-73b8cf47a0ce" />

Step 4: Now lets check if the view has been updated or not.

code:
```
select * from student where roll =3;
```

code:
```
select * from v_student where roll =3;
```

<img width="503" height="220" alt="image" src="https://github.com/user-attachments/assets/5593db29-1665-4f6f-bf20-ed85ed195484" />


Now as you can see that the view has not been updated where as table has been updated.

Step 5: Now let's use the refresh command.

code:
```
exec dbms_mview.refresh('v_student');
```

<img width="407" height="83" alt="image" src="https://github.com/user-attachments/assets/170c3bbe-ce55-4ebc-aef6-02a4dc0065cd" />

Step 6: Now let's check if the view has been updated or not.

code:
```
select * from v_student where roll=3;
``` 

<img width="522" height="146" alt="image" src="https://github.com/user-attachments/assets/de33b255-8c38-4350-972f-181bda617dfb" />


## How to create a materialized view with immediate refresh?

**Ans:** 

Step 1: Create a materialized view named emp_m1, with immediate refresh, so that when a user fires commit on the table the view is updated.

code:
```
CREATE MATERIALIZED VIEW emp_m1 BUILD IMMEDIATE REFRESH FORCE ON COMMIT ENABLE QUERY REWRITE  AS SELECT * FROM EMP;
```

<img width="1146" height="113" alt="image" src="https://github.com/user-attachments/assets/52bc96f4-4706-412b-92a3-dbf9e8c472e1" />

Step 2: Now let's update a column in the base table emp and commit it.

code:
```
update emp set sal=1500 where empno=7369;
```

code:
```
commit;
```

<img width="522" height="125" alt="image" src="https://github.com/user-attachments/assets/1e1ea1ea-62c0-4d8a-bb96-c9fcc90ca36a" />

<img width="212" height="100" alt="image" src="https://github.com/user-attachments/assets/65516e7f-e5ff-46d5-9272-56240f8df0be" />

Step 3: Now check if the table and view has been updated or not.

code:
```
select * from emp;
```

code:
```
select * from emp_m1;
```

<img width="933" height="437" alt="image" src="https://github.com/user-attachments/assets/1e727524-850b-4aff-933e-c9df9f34d07c" />

<img width="963" height="460" alt="image" src="https://github.com/user-attachments/assets/e6976158-b75b-4567-b66e-726ab72f12b1" />
