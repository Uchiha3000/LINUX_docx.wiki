# Architecture Assignment 2: Assignment on Architecture, Filesystem and user

## 1. How to check SGA size
code: desc v$sga 

code: select name, value,con_id from v$sga;

<img width="720" height="119" alt="image" src="https://github.com/user-attachments/assets/eb4be31b-1c96-4571-bdee-7a3307a04a22" />

<img width="441" height="239" alt="image" src="https://github.com/user-attachments/assets/1e7c88c5-6a06-409a-b5ed-46e99dffdea4" />

## 2. How to check database up/running

code: desc v$instance
code: select status from v$instance;

<img width="757" height="482" alt="image" src="https://github.com/user-attachments/assets/aaf20573-a0f9-42cb-9b0f-67619aa7117f" />

<img width="398" height="105" alt="image" src="https://github.com/user-attachments/assets/46e29501-87de-4c48-8384-67695be86a86" />

## 3. How to check Processes up/running

code: select count(*) as total_session from v$session;

<img width="636" height="164" alt="image" src="https://github.com/user-attachments/assets/43b9aa9a-8e1e-4859-a8c9-69bffe02531b" />


## 4. How to check Tablespace size

code: desc dba_data_files

code: col tablespace_name for a20

code: select tablespace_name, bytes/1024/1024 "Size in MB" from dba_data-files;

<img width="805" height="756" alt="image" src="https://github.com/user-attachments/assets/85e4dfc0-6292-4e02-824d-386173e5aa32" />


## 5. How to resize datafile

Step 1: Create a datafile.

code: create tablespace Akash datafile '/u01/app/oracle/oradata/PROD/Akash01.dbf' size 10M ;

Step 2: Now resize the datafile.

code: alter database datafile '/u01/app/oracle/oradata/PROD//Akash01.dbf' resize 50M;

<img width="760" height="102" alt="image" src="https://github.com/user-attachments/assets/096c265d-94ca-42ce-83be-dd4979dfdbaa" />


Step 3: Next check the datafile size has been resized to 50mb.

code: select file_id, file_name, tablespace_name, bytes/1024/1024 "Size in MB", online_status from dba_data_files;

## 6. How to offline datafile
Ans: You offline a datafile by offlining the tablespace it is in.

code: alter tablespace Akash offline;

<img width="400" height="77" alt="image" src="https://github.com/user-attachments/assets/9a0c36e5-a9a4-49bc-81a3-64956b022886" />


## 7. How to change processes parameter value

code: select name, value, issys_modifiable from v$parameter where upper(name)='PROCESSES';

code: alter system set processes=450 scope=spfile;

code: shu immediate

code: startup

code: select name, value, issys_modifiable from v$parameter where upper(name)='PROCESSES';

<img width="878" height="107" alt="image" src="https://github.com/user-attachments/assets/1aeab541-9c29-46a7-b95d-0420eab3841a" />
<img width="899" height="531" alt="image" src="https://github.com/user-attachments/assets/a0da2560-1a2f-4a44-95ff-2acdd258bb65" />

## 8. How to check archive location
code:
```
select name from v$archived_log;
```

<img width="1001" height="253" alt="image" src="https://github.com/user-attachments/assets/952bbe7e-5914-40fa-8e96-996d9630aa78" />

## 9. How to check datafile location

Step 1: View the columns of the view.

code: desc dba_data_files

<img width="643" height="426" alt="image" src="https://github.com/user-attachments/assets/5dcd0324-28e6-4ddd-8774-862d92b4eb6b" />

Step 2: Set the column sizes.

code: col file_name for a30 

Step 3: Check the columns.

code: select file_name from dba_data_files;

<img width="463" height="609" alt="image" src="https://github.com/user-attachments/assets/2168d5a2-45fa-4825-bc60-9fe415ee8f3b" />


## 10. How to check controlfile location

code: show parameter control_files

<img width="806" height="219" alt="image" src="https://github.com/user-attachments/assets/dbaa1a55-53e0-468b-83bd-df0f06ab5df4" />

## 11. How to check password file location

code: cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs

code: ls -rtl

<img width="817" height="391" alt="image" src="https://github.com/user-attachments/assets/679dedfa-ed2f-48ad-bb4d-c251fb28c201" />

## 12. How to check alert log file location

code:  cd /u01/app/oracle/diag/rdbms/prod/prod/trace/

<img width="667" height="67" alt="image" src="https://github.com/user-attachments/assets/b75aaedd-bdc8-4eac-938a-5fdb2e73340a" />

## 13. How to check redolog file location

code: desc v$logfile

code: select member from v$logfile;

<img width="842" height="401" alt="image" src="https://github.com/user-attachments/assets/abaa4323-a65d-4a14-8b3f-a94d3bfcb70a" />

## 14. How to drop tablespace

code: drop tablespace rumi including contents and datafiles;

<img width="688" height="124" alt="Screenshot 2026-03-09 125036" src="https://github.com/user-attachments/assets/98107ac6-f0ee-404d-8241-dedaba3d60ea" />

## 15. How to drop datafile

code: ALTER DATABASE DATAFILE '/u01/app/oracle/oradata/PROD/Akash01.dbf' OFFLINE DROP;

or 

alter tablespace akash drop datafile '/u01/app/oracle/oradata/PROD/Akash01.dbf';

## 16. How to create pfile from spfile

code: create pfile from spfile;

<img width="616" height="136" alt="image" src="https://github.com/user-attachments/assets/9b0fc1de-22ca-424c-809d-cded891f2297" />

## 17. How to create spfile from pfile

Step 1: Shutdown the database.

code: shu immediate

step 2: Start the database using pfile.

code: startup pfile='/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora';

Step 3: Create spfile from pfile.

code: create spfile from pfile;

<img width="973" height="435" alt="image" src="https://github.com/user-attachments/assets/cb8f2b9c-0daf-4403-a6e7-3b860c4e2fdd" />

## 18. How to check maxsize of the datafile

code: select file_id, file_name, tablespace_name, maxbytes/1024/1024 "Size in MB", online_status from dba_data_files;

<img width="1101" height="318" alt="image" src="https://github.com/user-attachments/assets/7e13e3d2-d8f2-480c-9125-4b845b42bd6a" />

## 19. How to create bigfile Tablespace

code: create bigfile tablespace akashdey datafile '/u01/app/oracle/oradata/PROD/akashdey01.dbf' size 512M;

<img width="1120" height="432" alt="image" src="https://github.com/user-attachments/assets/d13fb911-3c01-4cd3-80e6-7233058a40bf" />

## 20. How to create temporary tablepsace

code: create temporary tablespace tempots tempfile '/u01/app/oracle/oradata/PROD/temp01.dbf' size 10M;

<img width="919" height="73" alt="image" src="https://github.com/user-attachments/assets/8a46ab16-6b6c-45f1-8e68-69d17f87aa65" />

<img width="961" height="151" alt="image" src="https://github.com/user-attachments/assets/74861d2a-d078-4feb-8344-066b1728c0f6" />

## 21. How to create undo tablespace

code: create undo tablespace undots datafile '/u01/app/oracle/oradata/PROD/undo02.dbf' size 200M;

<img width="884" height="106" alt="image" src="https://github.com/user-attachments/assets/6091e9d3-d876-4572-8b36-35369d9fb091" />

<img width="1146" height="353" alt="image" src="https://github.com/user-attachments/assets/ad2a0972-fa01-4d15-904f-2dd38c6e9479" />

## 22. How to start database nomount

code: startup nomount

<img width="454" height="204" alt="image" src="https://github.com/user-attachments/assets/a44bac96-6948-4a9e-999b-6e3d68fba100" />

## 23. How to start database mount

code: startup mount

<img width="438" height="264" alt="image" src="https://github.com/user-attachments/assets/208c0960-5a15-42be-ae55-ec1423139f31" />

## 24. How to switch logfile

code: alter system switch logfile;

<img width="573" height="430" alt="image" src="https://github.com/user-attachments/assets/930615e3-e958-47ad-a503-2a3215ca657a" />

## 25. Create tablespace myprod and datafile myprod01.dbf

code: create tablespace myprod datafile '/u01/app/oracle/oradata/PROD/myprod01.dbf' size 10M;

<img width="838" height="69" alt="image" src="https://github.com/user-attachments/assets/623f0817-0020-4b76-a9e1-f960d2510d87" />

<img width="817" height="282" alt="image" src="https://github.com/user-attachments/assets/032eb7c5-9c18-461b-a9ef-0abce6809b66" />

<img width="741" height="152" alt="image" src="https://github.com/user-attachments/assets/2591c74b-6464-47bc-8aa0-7b13fbf70d73" />

## 26. Create user SHA?

code: create user SHA identified by oracle;

<img width="406" height="109" alt="image" src="https://github.com/user-attachments/assets/aad978d6-f48c-4ba5-ac95-45999c6462e4" />

## 27. Give quota 2GB to user SHA

code: alter user SHA quota 2G on users;

<img width="383" height="75" alt="image" src="https://github.com/user-attachments/assets/2bf18dad-5684-4ef7-90d3-a7f78c29ed41" />

## 28. Increase the quota size 2GB to 5GB

code: alter user SHA quota 5G on users;

<img width="376" height="106" alt="image" src="https://github.com/user-attachments/assets/4262686b-9216-46f3-adf4-997910e13e01" />

## 29. Give system permission to user SHA

code: grant create session, create table to SHA;

<img width="490" height="102" alt="image" src="https://github.com/user-attachments/assets/6644772f-0a5d-450c-b69d-aed54b22c094" />

## 30. Drop the user SHA

code: drop user SHA;

<img width="266" height="106" alt="image" src="https://github.com/user-attachments/assets/8d0beef6-492d-443e-b980-09a99a6fcbb4" />

## 31. Create another user with your first name and Set myprod as default tablespace

code: create user AKASH identified by oracle default tablespace myprod;

<img width="654" height="113" alt="image" src="https://github.com/user-attachments/assets/445a6214-09f4-4c41-852d-f266bd658e92" />

## 32. Give system privileges permission to user

code: grant create session, create table to AKASH;

<img width="537" height="106" alt="image" src="https://github.com/user-attachments/assets/1af412ba-d61b-4e93-8331-911611d4c049" />

## 33. Give select, Insert privileges of Employees table to your name user

code: grant select, insert on employees to AKASH;

<img width="490" height="68" alt="image" src="https://github.com/user-attachments/assets/69ccd954-743d-469e-a2b5-e8648edc05ba" />

## 34. Change the password of your name user

code: alter user AKASH identified by dey;

<img width="450" height="84" alt="image" src="https://github.com/user-attachments/assets/023410b7-2e7b-41a3-b83a-2b176f61e653" />

## 35. How to unlock user

code: alter user AKASH account unlock;

<img width="383" height="96" alt="image" src="https://github.com/user-attachments/assets/025c722c-cc3c-45ca-aab6-dd59e4bbc22f" />

## 36. How to check user login time

code: select username, logon_time from v$session;

<img width="695" height="805" alt="image" src="https://github.com/user-attachments/assets/0f790fbd-eac5-4092-909c-cec1dc23d79d" />

<img width="343" height="512" alt="image" src="https://github.com/user-attachments/assets/e639e4a5-b803-40e8-8c84-8fdbefdf8c95" />

## 37. how to check user last login time

code: select username, last_login from dba_users;

<img width="803" height="280" alt="image" src="https://github.com/user-attachments/assets/74d5d507-296b-426b-9614-49b07f5b14ea" />

## 38. How to check users object privileges

code: select grantee, owner, grantor, table_name, privilege from dba_tab_privs where grantee like 'AKASH';

<img width="1022" height="378" alt="image" src="https://github.com/user-attachments/assets/65e27753-d3ea-4856-9ca3-f4171905ab6a" />

## 39. How to check users system privileges

code: select grantee, privilege from dba_sys_privs where grantee like 'AKASH';

<img width="772" height="156" alt="image" src="https://github.com/user-attachments/assets/e3f32c35-4713-4b31-b63b-8b010bb7a74c" />

## 40. How to check active and inactive session

code: select username, status from v$session;

<img width="451" height="277" alt="image" src="https://github.com/user-attachments/assets/0efe90b9-a2ee-4ca9-83ac-5b93ca1c2790" />

## 41. How to check how many users in database

code: select count(*) from dba_users;

<img width="383" height="161" alt="image" src="https://github.com/user-attachments/assets/abbbfba1-9ca1-4b86-b530-762c3c3984cc" />

## 42. Create a synonym for hr.employees table

code: create public synonym employees for hr.employees; 

<img width="538" height="156" alt="image" src="https://github.com/user-attachments/assets/1d8dbd6b-f1e5-4c07-a7a0-2786489efd30" />

## 43. Write a script to grant all privileges of hr user to your name user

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


## 44. create a role rolename like Role_1

code: create role Role_1;

<img width="281" height="113" alt="image" src="https://github.com/user-attachments/assets/c755b62b-de0c-461d-8343-041bc3b7e3c8" />

## 45. How to give system privileges to role_1

code: grant create session, create table to Role_1;

<img width="492" height="138" alt="image" src="https://github.com/user-attachments/assets/0e5e7c5f-3fe0-40ab-a2d2-f498a8027eb8" />

## 46. How to give object privileges to role_1

code: grant select, insert, update on employees to Role_1;

<img width="541" height="122" alt="image" src="https://github.com/user-attachments/assets/1ce504ef-3853-4d22-8f08-f9dccb3ac02f" />

## 47. How to give role_1 privileges to new role

code: create role Role_2;

code: grant Role_1 to Role_2;


<img width="335" height="204" alt="image" src="https://github.com/user-attachments/assets/774f7c67-6019-4942-ac83-861137d32398" />

## 48. How to drop role

code: drop role Role_1;

<img width="295" height="115" alt="image" src="https://github.com/user-attachments/assets/7e84bda5-5af1-48cc-b04b-ea8d905ce171" />


