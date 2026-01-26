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

Step 3:  Now for this new tablespace to take effect we need to alter the system as ou can see in the picture below even though we created the new table space it is not showing.

code: show paramater undo_tablespace

code: alter system set undo_tablespace = undotbs2 scope=both;

code: show paramater undo_tablespace

<img width="789" height="265" alt="image" src="https://github.com/user-attachments/assets/39ddce0a-b7cf-43c1-bd1a-c84eb6d7b577" />


Step 4: Next drop the previous tablespace i.e. undotbs1.

code: drop tablespace undotbs1 including contents and datafiles;

Step 5: Now check if your datafile has been made or not.

code: select file_name from dba_data_files;

<img width="741" height="319" alt="image" src="https://github.com/user-attachments/assets/2822c226-80eb-410f-a45e-cea0eef5beb8" />

## How to check temporary file location?
code: select file_name from dba_temp_files;

<img width="816" height="138" alt="image" src="https://github.com/user-attachments/assets/bb5d0d17-cf99-44ab-859c-c24f983a6413" />
