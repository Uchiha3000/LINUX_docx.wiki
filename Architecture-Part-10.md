# Architecture Part 10

## How to create user and give him all privilege of Hr user table.

**Step 1: Find out all privilege of Hr user.**

code: conn / as sysdba

code: desc dba_objects

code: col owner for a20

code: col object_name for a20

code: col object_type for a20

code: select owner, object_name, object_type from dba objects where owner like 'HR' and object_type like 'TABLE';

**Step 2: Create user and list all Hr tables privilege**

code: create user dipanwita identified by oracle quota unlimited on users;

[Note: "quota unlimited on users" this means that you are granting the user DIPANWITA unlimited storage space in the USERS tablespace.]

code: grant create session, create view, create table to dipanwita;

[Note: **"grant select, update on hr.employees to dipanwita;"** this is granting privilege of one table named employees to dipanwita, the employees table owner is hr user.]

code: select 'grant select, update on '||owner||'.'||object_name||' to dipanwita;' from dba_objects where owner like 'HR' and object_type like 'TABLE';

[Note: Now we are getting the output as statement that will help us in granting select and update privilege of all tables of Hr user.]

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

select 'grant select, update on' || owner || '.' || object_name||' to dipanwita;' from dba_objects where owner like 'HR' and object type like 'TABLE';

spool off

set echo on

set heading on

set underline on

set feedback on

set pagesize 199

set verify on

@/home/oracle/dipanwita.sql

<img width="1919" height="919" alt="image" src="https://github.com/user-attachments/assets/a987420c-3e82-4b1e-9466-4e36b7c5c638" />

[Note:-
* SPOOL tells SQL to save (write) all output generated after this command into a file.  

* So **"spool/home/oracle/dipanwita.sql"** is used for saving the statement 
**"select 'grant select, update on' || owner || '.' || object_name||' to dipanwita;' from dba_objects where owner like 'HR' and object type like 'TABLE';**
**"** into the file location- /home/oracle/dipanwita.sql. 

* Next **spool off** means that it's stopped there is no longer any need to send queries to the file location-  /home/oracle/dipanwita.sql]