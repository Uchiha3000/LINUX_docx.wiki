# Architecture Part 10

## How to create user and give him all privilege of Hr user table.

**Step 1: Find out all privilege of Hr user.**

code: conn / as sysdba

code: desc dba_objects

code: col owner for a20

code: col object_name for a20

code: col object_type for a20

code: select owner, object_name, object_type from dba_objects where owner like 'HR' and object_type like 'TABLE';

<img width="663" height="579" alt="image" src="https://github.com/user-attachments/assets/c94b5444-fe67-4b62-84b7-0e188131baa4" />

<img width="286" height="61" alt="image" src="https://github.com/user-attachments/assets/b016befa-a3e2-428c-8ad8-eadc9885d424" />

<img width="964" height="304" alt="image" src="https://github.com/user-attachments/assets/a41d3f3c-003c-40c3-a706-70a4a20738ca" />


**Step 2: Create user and list all Hr tables privilege**

code: create user dipanwita identified by oracle quota unlimited on users;

[Note: "quota unlimited on users" this means that you are granting the user DIPANWITA unlimited storage space in the USERS tablespace.]

code: grant create session, create view, create table to dipanwita;

[Note: **"grant select, update on hr.employees to dipanwita;"** this is granting privilege of one table named employees to dipanwita, the employees table owner is hr user.]

code: select 'grant select, update on '||owner||'.'||object_name||' to dipanwita;' from dba_objects where owner like 'HR' and object_type like 'TABLE';

[Note: Now we are getting the output as statement that will help us in granting select and update privilege of all tables of Hr user.]

<img width="664" height="184" alt="image" src="https://github.com/user-attachments/assets/76ba7c92-4cb9-416b-899d-be7b10408bed" />


**Step 3: Create a file that will help in executing all the queries that is shown in the output above. In dollar prompt:-**

Code: vi privs.sql

**In side the privs.sql file type this code:**

set echo off

set heading off

set underline off

set feedback off

set pagesize

set verify off

spool/home/oracle/dipanwita.sql

select 'grant select, update on ' || owner || '.' || object_name||' to dipanwita;' from dba_objects where owner like 'HR' and object type like 'TABLE';

spool off

set echo on

set heading on

set underline on

set feedback on

set pagesize 199

set verify on

@/home/oracle/dipanwita.sql

<img width="1919" height="919" alt="image" src="https://github.com/user-attachments/assets/a987420c-3e82-4b1e-9466-4e36b7c5c638" />

<img width="960" height="1102" alt="image" src="https://github.com/user-attachments/assets/12989aba-4afd-4793-a1a1-cb3c5294a0e6" />


[Note:-
* SPOOL tells SQL to save (write) all output generated after this command into a file.  

* So **"spool/home/oracle/dipanwita.sql"** is used for saving the statement 
**"select 'grant select, update on' || owner || '.' || object_name||' to dipanwita;' from dba_objects where owner like 'HR' and object type like 'TABLE';**
**"** into the file location- /home/oracle/dipanwita.sql. 

* Next **spool off** means that it's stopped there is no longer any need to send queries to the file location-  /home/oracle/dipanwita.sql

* Now as you can see the grant sql queries are in dipanwita.sql file

<img width="483" height="180" alt="image" src="https://github.com/user-attachments/assets/06ce10a0-7e52-41b8-b7f9-b483904fd98c" />


]

**Step 3: Now we execute the file called privs.sql**

code: set feedback on

code: @/home/oracle/privs.sql

<img width="286" height="34" alt="image" src="https://github.com/user-attachments/assets/ec71da2d-ee0f-4cd3-bd26-603ec35d0827" />

<img width="386" height="42" alt="image" src="https://github.com/user-attachments/assets/481a7d33-c4f3-4c82-9899-79c776962e96" />

<img width="1203" height="624" alt="image" src="https://github.com/user-attachments/assets/5ca26b84-398c-47d0-902c-b704a155607d" />

<img width="596" height="523" alt="image" src="https://github.com/user-attachments/assets/fcb17517-d89a-4be0-95b2-7e1ceb3197ec" />

## How to revoke all privilege of Hr user tables from Dipanwita user?

Step 1: Check all privilege of Dipanwita user.

code: select grantee, privilege, table_name, owner, grantor from dba_tab_privs where grantee like 'DIPANWITA';

<img width="1222" height="771" alt="image" src="https://github.com/user-attachments/assets/b27e31bc-c11d-439b-b0f3-ede1376a2e2d" />

Step 2: Make a statement so that all revoke statements can be outputted at once.

code: select 'revoke '||privilege||' on '||owner||'.'||table_name||' from dipanwita;' from dba_tab_privs where grantee like 'DIPANWITA' and owner like 'HR';

<img width="1407" height="388" alt="image" src="https://github.com/user-attachments/assets/2e93e125-8940-4624-a749-45a4f786b67e" />

Step 3: Execute the outputted statement.

code: 

revoke SELECT on HR.REGIONS from dipanwita;

revoke SELECT on HR.COUNTRIES from dipanwita;

revoke SELECT on HR.LOCATIONS from dipanwita;

revoke SELECT on HR.DEPARTMENTS from dipanwita;

revoke SELECT on HR.JOBS from dipanwita;

revoke SELECT on HR.EMPLOYEES from dipanwita;

revoke SELECT on HR.JOB_HISTORY from dipanwita;

revoke UPDATE on HR.REGIONS from dipanwita;

revoke UPDATE on HR.COUNTRIES from dipanwita;

revoke UPDATE on HR.LOCATIONS from dipanwita;

revoke UPDATE on HR.DEPARTMENTS from dipanwita;

revoke UPDATE on HR.JOBS from dipanwita;

revoke UPDATE on HR.EMPLOYEES from dipanwita;

revoke UPDATE on HR.JOB_HISTORY from dipanwita;

<img width="650" height="578" alt="image" src="https://github.com/user-attachments/assets/f841c8f9-3926-47cb-8f50-8fe9a5960445" />

<img width="561" height="399" alt="image" src="https://github.com/user-attachments/assets/2fb40b59-318e-4f77-a716-52202c14cb7e" />

Step 4: Give it a final check that all the privilege has been revoked from Dipanwita user.

code: select grantee, privilege, table_name, owner, grantor from dba_tab_privs where grantee like 'DIPANWITA';

<img width="1028" height="109" alt="image" src="https://github.com/user-attachments/assets/fb2b9417-f1fc-4769-941f-9b4953e42705" />

## What is role in SQL?
**Ans:** A role in SQL is a named collection of privileges that can be granted to users or other roles to simplify privilege management.

In simple words instead of granting many privileges one by one to each user, a DBA:

* Groups related privileges into a role

* Grants that role to users

This makes security easier, cleaner, and more manageable.

For example- there are 30 new users and you have to give each one of them common privilege. Now if we individually grant or revoke them each privilege we can make mistake. So we give each privilege to a role and then we assign the role to the said users.

## How to create a role?
Step 1: Create a role called support.

code: create role support;

Step 2: Give system privilege and object privilege to the role called 'support'.

code: grant create session, create table, create synonym to support;

code: grant select on hr.departments to support;

Step 3: Check all privilege of Dipanwita user if she has any revoke them because we are grsnting her privilege through the role called support.

code: select grantee, privilege from dba_sys_privs where grantee like 'DIPANWITA';

code: revoke create session, create view, create table from dipanwita;

code: select grantee, privilege from dba_sys_privs where grantee like 'DIPANWITA';

[Note: The last one is for checking the users privilege one last time to make sure all system privilege has been removed.]

<img width="733" height="180" alt="image" src="https://github.com/user-attachments/assets/09adf72a-2464-4c57-b371-3f6d9b0db497" />

<img width="749" height="187" alt="image" src="https://github.com/user-attachments/assets/b46d72de-d4f6-4c69-b9e1-093f5556cbc9" />

Step 4: Give the role 'support' to Dipanwita user.

code: grant support to dipanwita;

 
### To check out object privilege use the view called 'dba_tab_privs' and system privilege use the view called 'dba_sys_privs'.
