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

## How to create a tempfile?
Step 1: Delete the previous tempfile.

code: rm temp01.dbf

<img width="725" height="293" alt="image" src="https://github.com/user-attachments/assets/dd7791ff-7700-48ec-af2f-6faebcd7ba61" />


Step 2: Create a new temp file.

code: create temporary tablespace temp02 tempfile '/u01/app/oracle/oradata/PROD/temp02.dbf' size 100M autoextend on next 10M maxsize 300M;

Step 3: Alter the table space for the changes to take place.

code: alter database default temporary tablespace temp02;

<img width="1267" height="250" alt="image" src="https://github.com/user-attachments/assets/4b386a7a-d5fb-4f04-b272-b6e7ef07c66a" />


Step 4: Now we check if the default temp table space has been set to temp02.

code: col PROPERTY_NAME for a30

code: col PROPERTY_VALUE for a30

code: select property_name, property_value from database_properties;

<img width="672" height="325" alt="image" src="https://github.com/user-attachments/assets/ea3c7d81-fc0f-4313-a6c0-cbe89744739d" />

<img width="969" height="830" alt="image" src="https://github.com/user-attachments/assets/29a1f273-0fa8-4a22-89eb-e88511a8a3f7" />


Step 4: Now we drop the previous table space.

code: drop tablespace temp including contents and datafiles;

<img width="547" height="107" alt="image" src="https://github.com/user-attachments/assets/173e886d-96ec-4fde-aecb-40e3b0ce7e20" />

Step 5: Now check in linux dollar prompt.

code: ls -rtl

<img width="730" height="288" alt="image" src="https://github.com/user-attachments/assets/4573dc50-ee1a-409b-995b-147b084a5703" />

## How to restore a backup on a different server?

Step 1: First of all shutdown the database and start it up again. Next go to RMAN.

code: shu immediate

code: startup

code: !rman target /

Step 2: Now take a full backup of database.

code: backup database plus archivelog;

Step 3: Go to the backup section in database where your full database backup is stored.

code: cd /u01/app/oracle/fast_recovery_area/PROD/

code: ls -l

code: cd backupset/2026_01_28/

Step 4: Copy all the backup of 2026_01_28 to a temp file called tmp. It is done so that we can access this temp file from Windows.

code: cp * /tmp/

code: ls -rtl /tmp/
