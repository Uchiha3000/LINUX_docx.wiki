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

code: cat /etc/oratab

<img width="834" height="566" alt="image" src="https://github.com/user-attachments/assets/ad53237b-1215-4d4b-a881-05560a8290bb" />

Step 10: Since we don't have a direct database called PROD we will make it, since the backup is of PROD database. Login as root user. 

code: su - root

<img width="839" height="176" alt="image" src="https://github.com/user-attachments/assets/3b8d2d83-c0c6-4ca0-909b-2f84e5fe565e" />

Step 11: Now we copy everything from the bkp directory of sf_software to u01 --> app.

code: cp -r /media/sf_Software/bkp /u01/app/

Step 12: Check if the bkp directory has been copied or not.

code: ls -l /u01/app/

<img width="630" height="143" alt="image" src="https://github.com/user-attachments/assets/80dfc592-7ff4-4d92-9c12-81867b296922" />

Step 13: Now change owner and mode and exit from root user.

code: chown -R oracle:oinstall /u01/app/bkp

code: chmod -R 755 /u01/app/bkp

code: exit

<img width="592" height="112" alt="image" src="https://github.com/user-attachments/assets/da4fad8c-d254-4b26-9218-9549e34aa618" />

Step 14: Check the files inside bkp if they are properly copied or not.

code: ls -l /u01/app/bkp/

<img width="917" height="179" alt="image" src="https://github.com/user-attachments/assets/650f3a64-0710-4fc0-a7c4-27a0d1fd655b" />

Step 15: Now in the machine 2 define the addition of a new database in oratab file.

code: vi /etc/oratab

<img width="398" height="19" alt="image" src="https://github.com/user-attachments/assets/401ea3f6-3462-4618-bca6-70dea7054d94" />

code: prod:/u01/app/oracle/product/19.0.0/dbhome_1:N

<img width="959" height="1105" alt="image" src="https://github.com/user-attachments/assets/88842865-4d92-46bc-a483-9eaf0be8695d" />

Step 16: Now we set the environment and start RMAN.

code: . oraenv

code: prod

code: rman target /

<img width="772" height="250" alt="image" src="https://github.com/user-attachments/assets/8c71088f-3198-4d8a-affb-35dd1fb0dc6a" />

Step 17: Now we start the database in no mount state from RMAN.

code: startup nomount

<img width="911" height="312" alt="image" src="https://github.com/user-attachments/assets/6a5042fe-8d09-4f72-a9ee-42fc826e3e09" />


Step 18: Now we restore the spfile from the control file backup because control file backup also contains backup of spfile.

code: restore spfile from '/u01/app/bkp/o1_mf_s_1223643948_nqjtpnsf_.bkp';

<img width="962" height="247" alt="image" src="https://github.com/user-attachments/assets/3add87f5-d334-43fd-8530-b99545ea4f08" />

See this is the new file path for control file backup in machine 2 "u01/app/bkp/o1_mf_s_1223643948_nqjtpnsf_.bkp", the file name is "o1_mf_s_1223643948_nqjtpnsf_.bkp".

This is the control file backup name.

<img width="987" height="112" alt="image" src="https://github.com/user-attachments/assets/538bbccf-bab2-4e56-babc-ee44d7665a67" />

Step 19: Now exit from RMAN, next enter SQL as sysdba and shutdown the database.

code: exit

code: sqlplus / as sysdba

code: shu immediate

<img width="718" height="424" alt="image" src="https://github.com/user-attachments/assets/e4b90b18-88ef-42dc-a2f3-4e6e290e89bd" />

Step 20: Next we create a pfile from spfile.

code: create pfile from spfile;

<img width="369" height="119" alt="image" src="https://github.com/user-attachments/assets/161153a1-e0c9-4fa3-9c0c-0111fa5a8fdc" />

Step 21: Now we create the folder path which is in initprod.ora file from new terminal but first we open the pfile that has all this paths.

[In LINUX prompt]

code: cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs/

code: ls -rtl

code: vi initprod.ora

<img width="741" height="226" alt="image" src="https://github.com/user-attachments/assets/144d0389-0d26-494c-a101-678d180350e5" />

Step 22: We copy the file path called "audit_file_dest" and control file from pfile called initprod.ora and we make those file paths. 

<img width="1707" height="872" alt="image" src="https://github.com/user-attachments/assets/59613768-a1ea-4fb0-be00-55721340f5e2" />

code: mkdir -p /u01/app/oracle/admin/prod/adump

code: mkdir /u01/app/oracle/oradata/PROD/

code: mkdir /u01/app/oracle/fast_recovery_area/PROD/

code: mkdir /u01/control/

Step 23: Now that we have created the file paths, we start up the database to no mount state again. The database will start from spfile, that we restored.

code: startup nomount 

<img width="464" height="229" alt="image" src="https://github.com/user-attachments/assets/9990e54a-3fe9-4d13-9765-7ad4349bda23" />

Step 24: Now we go to rman and restore control file and take the database to mount state.

code: !rman target /

code: restore controlfile from '/u01/app/bkp/o1_mf_s_1223643948_nqjtpnsf_.bkp';

code: alter database mount;

<img width="1046" height="477" alt="image" src="https://github.com/user-attachments/assets/0528b29b-8c92-46ee-b882-d61069bd2825" />
<img width="394" height="125" alt="image" src="https://github.com/user-attachments/assets/2931e089-b82a-4d47-902a-dfca24a62f96" />

Step 25: Now we tell the system where should he take restore from the backup basically define the backup path, which is now '/u01/app/bkp/' instead of  '/u01/app/oracle/oradata/PROD/'. If we don't set it then it will start searching from **'/u01/app/oracle/oradata/PROD/'**.

code: catalog start with '/u01/app/bkp/';

Type 'YES'.

<img width="932" height="708" alt="image" src="https://github.com/user-attachments/assets/87e7adde-3ac8-41de-a28c-67b311b7246c" />

This code detects our backup file.

Step 26: Now we finally restore and recover the database.

code: restore database;

<img width="939" height="375" alt="image" src="https://github.com/user-attachments/assets/84ec6b53-cfcc-4d1f-bbdf-48a7eab94928" />

<img width="940" height="549" alt="image" src="https://github.com/user-attachments/assets/75d81d47-8e25-4c56-a32b-2b51aff47b77" />

code: alter database open resetlogs;

<img width="682" height="201" alt="image" src="https://github.com/user-attachments/assets/e5985dae-518f-479b-9b6d-0102023411c8" />

Since the error is showing due to file log file path not being so in next step create the log file path.

Step 27: Create the log path '/u01/log'

code: mkdir /u01/log

<img width="414" height="39" alt="image" src="https://github.com/user-attachments/assets/024470e2-073f-424c-ab5d-0a7b9487997c" />

Step 29: alter database open resetlogs

code: alter database open resetlogs;

Step 30: Now that the database has been created we can check.

code: select name, open_mode from v$database;

<img width="617" height="308" alt="image" src="https://github.com/user-attachments/assets/54c278ce-1cc7-4f1a-b1aa-0191ca5fc9eb" />
