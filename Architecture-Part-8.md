# Architecture Part 8- Using DCL of SQL

## Q. How many users are there and under which tablespace they exist? or How to check all my users?
code: col username for a20
code: col default_tablespace for a20
code: select username, default_tablespace from dba_users;

<img width="448" height="42" alt="image" src="https://github.com/user-attachments/assets/3286f986-cc86-4e61-abd7-a6ba5b91a5b1" />

<img width="590" height="630" alt="image" src="https://github.com/user-attachments/assets/4de8921c-4672-4585-b3a9-9d3101948d76" />

<img width="401" height="193" alt="image" src="https://github.com/user-attachments/assets/1fc0bca7-c865-43de-9c82-c23b3f598e3f" />

## Q. How to create a user?
code: create user dhanraj identified by oracle;

[The word that comes after identified by is the password of that user, here dhanraj user has the password oracle. Also make sure when you run the above code you should be loggged in as sys user.]

[Normal users that we will create will be under the tablespace named users]

<img width="541" height="348" alt="image" src="https://github.com/user-attachments/assets/bc199b45-78e7-46e3-b11f-cccb9412a92c" />

<img width="518" height="457" alt="image" src="https://github.com/user-attachments/assets/da8427fd-ed41-4332-ba4e-0ffd0b2d7565" />

## Q. How many types of privilege are there?
Ans: There are two types of privilege **system privilege** and **object privilege**.

 **System privilege:** They are creating session, view, table, users, etc. All these privilege comes under system privilege.

 **Object privilege:** Suppose Dhanraj wants to access the HR users employees table. So Dhanraj has to approach the admin, he/she will give privilege of **select or insert or update** on HR employees table. All these privilege comes under object privilege.

## Q. How to connect to a user after creating it?
Ans: We can't just connect to a user right after creating it. 

<img width="710" height="495" alt="image" src="https://github.com/user-attachments/assets/9d49ab2c-0d17-4a33-9fdb-6b26a52640c4" />

As you can see the user dhanraj exists but we can't connect to it because we don't have privilege or permission for logging in. To get this permission we have to get connect to sys user. From sys user we have to give object privilege to Dhanraj.

code: conn / as sysdba

code: grant create session, create table to dhanraj;

code: conn dhanraj/oracle

<img width="523" height="138" alt="image" src="https://github.com/user-attachments/assets/ed31057b-1058-4d95-8a18-6f1ae11665a4" />

See now we are connected to Dhanraj user. Plus we gave the permission to create table to Dhanraj so we should be able to create table as Dhanraj user.

<img width="455" height="221" alt="image" src="https://github.com/user-attachments/assets/df299584-492f-4726-b6f8-6f6e92aecfd0" />

<img width="740" height="141" alt="image" src="https://github.com/user-attachments/assets/32d033f7-f02b-4e94-a587-495405bb0e60" />

## Q. How to insert values in the t1 table which we created with the new user Dhanraj? Or How to give user insert or writing permission for a table?
Ans: 

Step 1: Connect to sys user.

code: conn / as sysdba

Step 2: Now give the user Dhanraj the permission to write up to 10mb space on the tablespace named user.]

code:  alter user dhanraj quota 10M on users;

Step 3: Connect to Dhanraj user and insert value in the table.

code: conn dhanraj/oracle

code: insert into t1 values(1);

code: select * from t1;

<img width="444" height="362" alt="image" src="https://github.com/user-attachments/assets/9ecf6836-67b8-4e59-aff3-0d8a0096df2d" />

## Q. How to check out employees table of Hr user from Dhanraj user?
Ans: We have to give permission to Dhanraj user as sys user to view Hr user employees table.

code: conn / as sysdba

code: grant select, insert, update on hr.employees to dhanraj;

code: conn dhanraj/oracle

code: select employee_id from hr.employees;

<img width="866" height="428" alt="image" src="https://github.com/user-attachments/assets/c5d6965b-7f22-485e-9881-dd6909da214b" />

<img width="296" height="265" alt="image" src="https://github.com/user-attachments/assets/590a4dad-debd-455a-b548-c3dde4070fe6" />

## Q. How to revoke or remove permission from a user?
Ans: Here we are revoking the permission from Dhanraj user. First login to sys user, then typr the code given below.

code: revoke create session from dhanraj;

<img width="830" height="398" alt="image" src="https://github.com/user-attachments/assets/23dc501e-0e7e-4acc-9ff9-64ca305bfa96" />

## Q. How to check which system permissions or privileges does a user have?

Ans: 

Step 1: Describe the view dba_sys_privs

code: desc dba_sys_privs

<img width="697" height="167" alt="image" src="https://github.com/user-attachments/assets/28e2f35a-201a-4366-93d9-f6e9cae92473" />


Step 2: Set the column width of grantee and privilege column.

<img width="390" height="44" alt="image" src="https://github.com/user-attachments/assets/61bae7a7-b0d9-4a26-a1e6-a472319d7878" />

Step 3: Select the rows from the column grantee and privilege where there is Dhanraj name in grantee column.

code: select grantee, privilege from dba_sys_privs where grantee like 'DHANRAJ';

<img width="837" height="138" alt="image" src="https://github.com/user-attachments/assets/708df631-c71d-4743-801f-f0dde6c43a1c" />

## Q. How to check out object privilege of the user named Dhanraj?
Ans: 

Step 1: Describe the view dba_tab_privs.

code: desc dba_tab_privs 

<img width="729" height="260" alt="image" src="https://github.com/user-attachments/assets/49b6be9d-da67-4803-9ecf-35a8500c9442" />


Step 2: Set the columns.

code: col owner for a20

code: col table_name for a20

code: col grantor for a20

code: col privilege for a20

Step 3: set the line width to 150.

code: set line 150

<img width="169" height="44" alt="image" src="https://github.com/user-attachments/assets/e614b68b-04ce-49f1-b816-3fcde72f5efd" />


Step 4: Selects the columns from the view dba_tab_privs where grantee is user Dhanraj.

code: select grantee, owner, table_name, grantor, privilege from dba_tab_privs where grantee like 'DHANRAJ';

<img width="976" height="162" alt="image" src="https://github.com/user-attachments/assets/a9b62940-267f-4ff2-b45d-4dd4e435527f" />

Now from this image above we can explain, that the user dhanraj has the privilege to insert, update and select in the employees table. The owner of the table is HR, he is also the grantor and Dhanraj user is the grantee.

## Q. What is synonym and why do we need it?
Ans: It is basically two different words with the same meaning.(ex- happy and joyful). 

code: select employee_id from hr.employees;

Here if we create a synonym for the words "hr.employees" for the above code then any other user can't tell which table and whose table we are selecting. The main reason of creating a synonym is keeping the anonymity of the table and its creator. So if I give a privilege to a synonym then then the table name and it's owner's username will be hidden.

There are two types of synonym- **public synonym** and **private synonym**. 

## Q. How to create public synonym?
code: create public synonym employees for hr.employees;  

[Note: The first employees is the synonym name for hr users table which is also named employees]

<img width="538" height="156" alt="image" src="https://github.com/user-attachments/assets/c8fff6c8-f2af-4e7b-ab98-e09d84a110c8" />

## Q. How to check which synonym represents which table represents which synonyms?
Ans: There is a view called "dba_synonyms", here we can check which synonyms represent which tables.

code: desc dba_synonyms

code: col synonym_name for a20

code: col table_owner for a20

code: select owner, synonym_name, table_owner, table_name from dba_synonyms;
  
code: select owner, synonym_name, table_owner, table_name from dba_synonyms where table_owner like 'HR' and table_name like 'EMPLOYEES';

<img width="1334" height="151" alt="image" src="https://github.com/user-attachments/assets/88249eb3-8212-4f3b-ac78-ed76bfd80ec7" />


## Q. How to give privilege to Dhanraj on HR's table, employees using synonym?
Ans: Since Dhanraj already has a object privilege we have to revoke it first.

Step 1: Revoke the object privilege from Dhanraj user.

code: revoke select, insert, update on hr.employees from dhanraj;

Step 2: Grant privilege to dhanraj.

code: grant select, insert, update on employees to dhanraj;

Step 3: Check if the privilege works from Dharaj user.

code: conn dhanraj/oracle  

code: select employee_id, first_name from employees;

[Note: Here **"employees"** is a synonym for hr.employees.]

<img width="636" height="128" alt="image" src="https://github.com/user-attachments/assets/a69844af-cea5-4ebc-b1d8-bf2ee6eacc60" />

<img width="488" height="331" alt="image" src="https://github.com/user-attachments/assets/673570cc-4b96-4914-adba-6e7949ac861a" />

<img width="310" height="235" alt="image" src="https://github.com/user-attachments/assets/e60dab85-0584-4b3c-b188-24a354424251" />

## Q. How to create a user named Akash under dev tablespace?
code: create user akash identified by oracle default tablespace dev quota unlimited on dev;

Check if Akash user exists

code: select username, default_tablespace from dba_users;

## Q. How to make Dhanraj give create view system privilege to Akash?
Step 1: Login to sys user.

Step 2: Give Dhanraj user admin access for creating view. This means Dhanraj can give access to any user for creating view.

code:  grant create view to dhanraj with admin options;

Step 3: Login to Dhanraj and give user Akash access to create view.

code: conn dhanraj/oracle

code: grant create view to akash; 
  
## Q. How to create private synonym?
Ans: 
code: conn / as sysdba
code: grant  create session to akash;
code: grant  create synonym to dhanraj;
code: conn dhanraj/oracle
code: create synonym dept for hr.departments;
[Note: This is a private synonym, user dhanraj can create it but he can't use it and view  it also other users can't use it.]
code: conn / as sysdba
code: select owner.synonym_name, table_owner, table_name from dba_synonyms where table_owner like 'HR' and table_name like 'DEPARTMENTS';
 