# Architecture Part 20- Backup Part 3

### [Undo and temp data file once deleted can' be recovered by normal backup method]

## How to check undo tablespace value?

[In SQL prompt]

code: show paramater undo_tablespace

<img width="768" height="161" alt="image" src="https://github.com/user-attachments/assets/6715fac4-abdd-47f1-b98a-badbe5f0f3bd" />


## How to recover undotbs01.dbf data file?
Ans: If it gets deleted we will create a new undo tablespace, add a datafile and remove the undotbs1 table space.

Step 1: Go to PROD directory where all datafile control file stays and remove your previous undotbs01.dbf file.

code: cd /u01/app/oracle/oradata/PROD/

code: rm undotbs01.dbf

<img width="702" height="623" alt="image" src="https://github.com/user-attachments/assets/0a595ce1-43ae-4d00-b10c-36c8032ef958" />

Step 2: Create a new undotbs datafile and tablspace.

code: create undo tablespace undotbs2 datafile '/u01/app/oracle/oradata/PROD/undotbs02.dbf' size 200M autoextend on next 10M maxsize 500M;

<img width="1373" height="247" alt="image" src="https://github.com/user-attachments/assets/3866b382-f279-467c-9738-71081027a866" />

Step 3:  Now for this new tablespace to take effect we need to alter the system but first check if the new table space is in the database or not..

code: show paramater undo_tablespace

code: alter system set undo_tablespace = undotbs2 scope=both;