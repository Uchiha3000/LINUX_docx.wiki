# Architecture Part 19- Backup Part 2

## Incremental Backup

There are two types- Incremental Cumulative Backup and Incremental Differential backup.

<img width="1674" height="526" alt="image" src="https://github.com/user-attachments/assets/22b500ac-a157-4026-8e72-3cb5d3453459" />

First you have to take level 0 backup. Level 0 backup is a full database backup, with a note at the end saying when the backup was taken and the last SCN number.

### Interview Question: What is the difference between Level 0 and full database Backup?
Ans: Level 0 backup is a full database backup, with the only difference being, a note at the end of level 0 backup saying when the backup was taken and the last SCN number.

## How Incremental Differential Backup work?
Ans: Lets take an example, during the Sundays at 12 pm the level 0 backup takes place. So now from Sunday 12 pm to Monday 12 pm all the data block or block that are changed only those blocks are taken as a backup. Like in Monday we created a new table and in employee table we insert and updated some values in table. So two blocks are changed, so only those two blocks will be taken as backup. On Monday it searches from level 0 backup of Sunday it finds it and takes the backup of all the blocks that are changed after that, this is Level 1 backup.

In Tuesday it will search for level 1 backup of Monday, after it is found, it will take the backup of all the blocks that are changed after that this will be level 1 backup of Tuesday. One thing to note is that in Incremental Backup it always searches for level 1 backup if it can't find it then it searches for last level 0 backup. Once that is found it will take a backup of all the data blocks that are changed after that last level 0 backup. If it can't find level 0 backup then it takes a full database backup.

<img width="752" height="590" alt="image" src="https://github.com/user-attachments/assets/2c6778a0-c3cd-4dab-8fad-c83777c4a216" />

## What is level 0 backup?
Ans: It is taking backup of the database from the day it was created till the present date. It similar to a full database backup with the only difference being, it ends with a   note saying when the backup was taken or last backup date and the last SCN number.

## How Incremental Cumulative Backup work?
Ans: Lets take a example, in Sunday we take a level 0 backup and for the rest of the week it will search for the last level 0 backup and takes a level 1 backup of all the blocks that are made changes after that. It is unlike Incremental Differential Backup where it always searches for level 1 backup first, here it always searches for level 0 backup. Compared Incremental Differential Backup this Backup will take more time.

<img width="673" height="561" alt="image" src="https://github.com/user-attachments/assets/88330889-5ec7-42ab-ba61-35adfcc3023b" />


## How to check if we have backup or not?
**Step 1** Go to RMAN prompt. 

[In LINUX prompt]

code: rman target /

code: list backup;

<img width="1168" height="637" alt="image" src="https://github.com/user-attachments/assets/1fb383ac-58a7-4892-a03a-6db35d24e425" />

<img width="1062" height="207" alt="image" src="https://github.com/user-attachments/assets/8eb52511-41a8-446f-bae2-24644ae90f41" />

### Control file and spfile are taken as auto backup.

## What is the location of auto backup?
code: cd /u01/app/oracle/fast_recovery_area/PROD/autobackup/

code: ls -rtl

code: 2026_01_23

[Note: This is the autobackup that was taken today. You can see it by seeing the directory name after autobackup:

/u01/app/oracle/fast_recovery_area/PROD/autobackup/2026_01_23/o1_mf_s_1223253499_nq4xf4f5_.bkp

**2026_01_23**- It is the directory with todays date defining when the backup was taken

**o1_mf_s_1223253499_nq4xf4f5_.bkp**- Auto Backup file name

]

<img width="908" height="300" alt="image" src="https://github.com/user-attachments/assets/a04f7c44-2bf0-4aa6-9c00-991dbb3047b0" />


## Interview Question: When does the auto backup of control file is taken or when does a auto backup start in database?
Ans: 

## How to see only expired backups?
code: list expired backup;

## Activity delete all backups and take a full database backup.

Step 1: Delete all backups. 

code: cd /u01/app/oracle/fast_recovery_area/PROD/backupset/

code: rm -rf *

[Note: Code for deleting everything]

<img width="419" height="121" alt="image" src="https://github.com/user-attachments/assets/5a782a4e-8c25-41e5-b26d-0ad8b19bc291" />


Step 2: GO to rman and list all the backups. Now the interesting thing over here is we know we deleted all the backups in LINUX but we still see the backups in the list all backup code.

code: rman target /

code: list backup;

<img width="941" height="470" alt="image" src="https://github.com/user-attachments/assets/ab2ae084-b327-4d8b-949a-c3fc70adca3e" />

<img width="942" height="688" alt="image" src="https://github.com/user-attachments/assets/7df0d633-7735-4b0b-9519-93e97e89842f" />

<img width="949" height="358" alt="image" src="https://github.com/user-attachments/assets/51280b14-2338-44f3-b8e7-cd5cb5c2e93c" />


Step 3: Now to differentiate between the backups that are deleted and not deleted, we cross check the backups using this code.

code: crosscheck backup;

<img width="1412" height="685" alt="image" src="https://github.com/user-attachments/assets/d8d2ed33-d79c-439c-9613-9f13176489c7" />


Now as you can see there are EXPIRED backup and AVAILABLE backups. The expired backups means that these backups are deleted physically.

Step 3.5: Next we delete the control file auto backup.

code:  cd /u01/app/oracle/fast_recovery_area/PROD/autobackup/

code: ls -l 

code: rm -rf *

code: ls -l

<img width="712" height="332" alt="image" src="https://github.com/user-attachments/assets/c54ba374-a8eb-4567-9833-ab0a8fa59469" />


Step 4: Next we check the retention policy of backups.

[In RMAN prompt:]

code: show all;

<img width="943" height="392" alt="image" src="https://github.com/user-attachments/assets/48812035-3616-4b74-b394-ae13515d3b10" />


As you can see the "RETENTION POLICY TO REDUNDANCY 1" means that after 1 day our backup will get obsolete. "BACKUP OPTIMIZATION OFF" means it is not being compressed, but even if we  compress it won't reduce the size much because it is a binary file.

Step 5: Now we want the expired backup to be deleted.

code: delete expired backup;

Now it will ask for confirmation type YES.

<img width="1402" height="462" alt="image" src="https://github.com/user-attachments/assets/1e7f07ca-dc35-4acd-a0a2-86aded23369f" />

<img width="1289" height="489" alt="image" src="https://github.com/user-attachments/assets/58544c79-52dd-427a-bee2-7d3fc8a38a2e" />

Step 6:  Now crosscheck the backups.

code: crosscheck backup;

code: list backup;

<img width="560" height="233" alt="image" src="https://github.com/user-attachments/assets/dddc1ee2-913c-4108-a34c-d65264bc1931" />


As you can see that no backups are there.

Step 7: Now we take full backup.

code: backup database plus archivelog;

<img width="681" height="410" alt="image" src="https://github.com/user-attachments/assets/0762ba26-ae1b-4896-a48e-cd53e925175a" />

<img width="1447" height="318" alt="image" src="https://github.com/user-attachments/assets/64e113f1-a0d9-4af5-803d-1cfdba98f583" />


Step 8: 

## How to take level 0 backup?
code: backup incremental level 0 database;

code: list backup;

<img width="1417" height="451" alt="image" src="https://github.com/user-attachments/assets/e05253c3-93ce-4b1a-80f2-0289548d1e42" />

<img width="1221" height="487" alt="image" src="https://github.com/user-attachments/assets/f090b6b0-9ef7-4850-8bda-bc7ee31efa21" />


## How to take level 1 backup?
code: backup incremental level 1 database;

<img width="1428" height="468" alt="image" src="https://github.com/user-attachments/assets/16f05288-6b7f-4c2f-8635-a6b7845ad480" />


## How to take cumulative backup?
code: backup incremental level 1 cumulative database;

<img width="1402" height="469" alt="image" src="https://github.com/user-attachments/assets/fc368d1d-7166-4be4-98ca-e0330ea28646" />


## How will you restore your database if your spfile, pfile, control file, redo log file everything is deleted?

Step 1: First of all delete the existing control file backup files.

code: cd /u01/app/oracle/fast_recovery_area/PROD/autobackup/

code: ls -rtl

code: rm -rf *

<img width="1818" height="247" alt="image" src="https://github.com/user-attachments/assets/3e0f46da-9578-4782-ba81-99b35c9199bb" />

Step 2: Delete all existing backups.

code: cd /u01/app/oracle/fast_recovery_area/PROD/backupset/

code: rm -rf *

<img width="1158" height="90" alt="image" src="https://github.com/user-attachments/assets/bd3c1d01-ccfb-449d-9835-322c63b4b9f8" />

Step 3: Take the backup of full database.

code: backup database plus archivelog;

<img width="1432" height="602" alt="image" src="https://github.com/user-attachments/assets/ae651d77-17a9-4ef7-a53d-e2cf5f06be41" />

<img width="1898" height="213" alt="image" src="https://github.com/user-attachments/assets/a7853bb0-7c38-4069-bafc-ef81a25c6133" />

Step 4: Now we delete all control file, data file, redo log file, paramaeter files like spfile and pfile.

code: cd /u01/app/oracle/PROD/

<img width="1469" height="114" alt="image" src="https://github.com/user-attachments/assets/db78f823-7ce2-43bc-a49f-30d7303f54a0" />

code: ls -l

<img width="1658" height="827" alt="image" src="https://github.com/user-attachments/assets/75b4c988-31aa-47ff-af2c-25262ac1cffb" />

Now we delete all these files.

code: rm *

code: ls -l

<img width="331" height="55" alt="image" src="https://github.com/user-attachments/assets/99d7e4e4-f889-4d7b-b4f3-27929701dd7b" />

Now we are removing the parameter files i.e. spfile and pfile.

code: cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs 

code: ls -rtl

code: rm spfileprod.ora;

code: rm initprod.ora;

<img width="1018" height="108" alt="image" src="https://github.com/user-attachments/assets/3298d697-2eff-4caa-a4f6-5cbda3576d77" />

Now we delete the extra control file.

code: cd /u01/app/oracle/fast_recovery_area/PROD/

code: ls -l

code: rm control02.ctl

<img width="1628" height="619" alt="image" src="https://github.com/user-attachments/assets/022a7664-d563-4519-80b4-851e4d2fa295" />

Step 5: Now in this situation we have to shutdown the database.

So first of all we exit RMAN. Then we enter SQL.

code: sqlplus / as sysdba

<img width="1459" height="449" alt="Screenshot 2026-01-24 154923" src="https://github.com/user-attachments/assets/4fc0ea5c-6659-4be1-b8c3-c46c7f92ac18" />


Step 6:  Now we shutdown the database.

code: shu abort

<img width="537" height="140" alt="image" src="https://github.com/user-attachments/assets/273f152b-24ea-47be-a6cb-166221e542f3" />
 
Step 7: Now if we try to startup the database but we can't.

code: startup

<img width="748" height="61" alt="image" src="https://github.com/user-attachments/assets/33a30f83-34e4-4cfc-9ee9-8207bce93c7e" />

Step 8: Now we recover the database. Firstly we exit SQL. Then we set the environment

code: . oraenv

code: prod

Step 9: Since we don't have spfile and pfile we can't start the database using SQL so start the database from RMAN. Since RMAN has the power to no mount the database.

code: rman target /

code: startup nomount

<img width="1910" height="833" alt="image" src="https://github.com/user-attachments/assets/fc651989-2375-40e8-b3c3-9423083913b0" />

<img width="397" height="129" alt="image" src="https://github.com/user-attachments/assets/61e75c18-d2f1-4c50-8f9a-042004b7b57f" />

See it has created a structure by force. It is a structure of its own making. 

Step 10: Now we restore our spfile. Go to the backup area of control file and check it's file laction and file name.

[We are going to the backup place of control file because spfile and control file are stored in the same location]

code: cd /u01/app/oracle/fast_recovery_area/PROD/autobackup/2026_01_21/

code: pwd

code:  ls -l

<img width="1462" height="192" alt="image" src="https://github.com/user-attachments/assets/9ce72ba0-4845-41e4-b119-0eaf3392c161" />

Step 11: Now we restore the spfile, go to RMAN and type.

code: restore spfile from '/u01/app/oracle/fast_recovery_area/PROD/autobackup/2026_01_21/ol_mf_s_1223150236_nqlrl50s_.bkp';

<img width="1917" height="511" alt="image" src="https://github.com/user-attachments/assets/95031db0-d7e8-4e5f-b3f3-47ab153b9581" />

Step 12: Now since spfile is restored we shutdown the database and start it up again. Since database is in no mount state we exit RMAN and enter SQL and then we shutdown the database.

code: exit

code: sqlplus / as sysdba

code: shu immediate

<img width="1733" height="709" alt="image" src="https://github.com/user-attachments/assets/83d51500-e918-4c17-81e6-bd6235cd753e" />

code: startup nomount

<img width="980" height="356" alt="image" src="https://github.com/user-attachments/assets/47311446-94b7-4dab-82ef-33ad92ca0619" />


Step 13: Now we restore the control file by going into RMAN again.

code: restore controlfile from '/u01/app/oracle/fast_recovery_area/PROD/autobackup/2026_01_21/ol_mf_s_1223150236_nqlrl50s_.bkp';

<img width="1901" height="376" alt="image" src="https://github.com/user-attachments/assets/4d3013b1-bae1-43eb-88a2-6d727356245d" />

Step 14: Now that our control file has been restored we can start our database in mount state.

code: alter database mount;

<img width="635" height="192" alt="image" src="https://github.com/user-attachments/assets/5d7f00fa-1017-4946-b5aa-2006281a585e" />

Step 15: Now we have to restore the full database.

code: restore database;

<img width="956" height="626" alt="image" src="https://github.com/user-attachments/assets/66abad1f-f449-4f78-b6f0-59ff232b2567" />
<img width="1919" height="714" alt="image" src="https://github.com/user-attachments/assets/a735a9ff-6f1a-4518-81d7-aaaa7d23570e" />

Step 16: Now we recover database.

code: recover database;

<img width="1917" height="717" alt="image" src="https://github.com/user-attachments/assets/4179284d-87ed-49ef-b989-cf4e5d8e331a" />

Step 17: Check if the log files are restored or not.

code: ls -l /u01/app/oracle/oradata/PROD/

<img width="1464" height="495" alt="image" src="https://github.com/user-attachments/assets/6403e374-526a-43f9-8e4e-32f867fea95d" />

Step 17: Now we restore the log files

code: alter database open resetlogs;

<img width="745" height="147" alt="image" src="https://github.com/user-attachments/assets/6fca897e-fd08-4bf7-b017-ccdabc9594a2" />

Check the log files again.

code: ls -l /u01/app/oracle/oradata/PROD/

<img width="1340" height="722" alt="image" src="https://github.com/user-attachments/assets/b592dedd-b2cb-4c1e-8225-9cb0cffb7e59" />

Step 18: Now we enter SQL again and check if all our data files are restored.

code:  sqlplus / as sysdba

code: select file_name from dba_data_files;

<img width="1563" height="651" alt="image" src="https://github.com/user-attachments/assets/0ea4965a-181c-4582-89fd-d144943513d4" />

As you can see all our data files are stored. Now our database is restored.
