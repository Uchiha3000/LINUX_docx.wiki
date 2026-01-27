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

<img width="778" height="335" alt="image" src="https://github.com/user-attachments/assets/7cb86dca-4bf5-49a3-a172-e22e1ada06ad" />


Step 2: Now take a full backup of database.

code: backup database plus archivelog;

<img width="1532" height="744" alt="image" src="https://github.com/user-attachments/assets/fda9be7d-6144-4908-8070-5ac2c79bff57" />

<img width="1421" height="321" alt="image" src="https://github.com/user-attachments/assets/20f75f85-77df-4dce-833a-97d04f426d31" />

Step 3: Go to the backup section in database where your full database backup is stored.

code: cd /u01/app/oracle/fast_recovery_area/PROD/

code: ls -l

code: cd backupset/2026_01_27/

<img width="760" height="196" alt="image" src="https://github.com/user-attachments/assets/0a9bc397-bf05-4530-9a14-800a85fb227d" />


Step 4: Copy all the backup of 2026_01_27 to a temp file called tmp.

code: cp * /tmp/

code: ls -rtl /tmp/

<img width="1389" height="505" alt="image" src="https://github.com/user-attachments/assets/2deb94b0-725f-4e1e-b5c5-32796b9b9567" />


Step 5: Now we copy all the control file backup and put them to temp file too.

code: cd /u01/app/oracle/fast_recovery_area/PROD/

code: ls -l

code: cd autobackup/2026_01_27/

code: ls -rtl

code: cp * /tmp/


<img width="834" height="254" alt="image" src="https://github.com/user-attachments/assets/75e2bcbc-472d-4806-9c6e-83262576cd39" />

Step 6: Now we log in as root user.

code: su - root

[Note: Give the password, for here it is "oracle".]

<img width="826" height="68" alt="image" src="https://github.com/user-attachments/assets/7f5ec175-8def-426f-a4c1-daf6e44103f0" />


Step 7: Now as root user we search in the tmp file for any file ending with .bkp, it is for backup.

code: ls -l /tmp/*.bkp

<img width="962" height="95" alt="image" src="https://github.com/user-attachments/assets/dcc3752a-0956-45b8-b46c-2bedbb29eeed" />


Step 8: Now to access all this backup files from Windows, we create a directory called bkp in the sf_software folder. This sf_software is a shared folder that we created at the beginning of the course during VMbox installation.

<img width="983" height="1117" alt="image" src="https://github.com/user-attachments/assets/048addba-4711-439b-85ac-e87b3cdab693" />


code: mkdir /media/sf_Software/bkp

Now copy all the .bkp files from temp folder to sf_Software folder in bkp directory.

code: cp /tmp/*.bkp /media/sf_Software/bkp/

<img width="601" height="51" alt="image" src="https://github.com/user-attachments/assets/be4e10fb-b2a7-4ae9-8b17-53ab7eecc7dd" />


As you can see all the backup from the VMbox can now be seen from Windows.

<img width="1162" height="322" alt="image" src="https://github.com/user-attachments/assets/a9e8abfa-469d-4ebf-9188-568206831e45" />

<img width="1112" height="409" alt="image" src="https://github.com/user-attachments/assets/f3a6e4ad-4f7d-4746-9289-a1b8c2c63285" />

Step 9: Now go to machine 2 since we are restoring the database of machine 1 in machine 2 or restoring the backup in a different server than the original one. Check all the databases in machine 2.

code: cat /etc/oratab/

<img width="834" height="566" alt="image" src="https://github.com/user-attachments/assets/ad53237b-1215-4d4b-a881-05560a8290bb" />

Step 10: Since we don't have a direct database called PROD we will make it, since the backup is of PROD database. Login as root user. 

code: su - root

<img width="839" height="176" alt="image" src="https://github.com/user-attachments/assets/3b8d2d83-c0c6-4ca0-909b-2f84e5fe565e" />

Step 11: Now we copy everything from the bkp directory of sf_software to u01 --> app.

code: cp -r /media/sf_Software/bkp /u01/app/