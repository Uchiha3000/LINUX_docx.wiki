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

## 

Step 1: Delete all backups. 

code: cd /u01/app/oracle/fast_recovery_area/PROD/backupset/

code: rm -rf *

[Note: Code for deleting everything]

Step 2: GO to rman and list all the backups. Now the interesting thing over here is we know we deleted all the backups in LINUX but we still see the backups in the list all backup code.

code: rman target /

code: list backup;

Step 3: Now to differentiate between the backups that are deleted and not deleted, we cross check the backups using this code.

code: crosscheck backup;

Now as you can see there are EXPIRED backup and AVAILABLE backups. The expired backups means that these backups are deleted physically.

Step 3.5: Next we delete the control file auto backup.

code:  cd /u01/app/oracle/fast_recovery_area/PROD/autobackup/

code: ls -l 

code: rm -rf *

code: ls -l

Step 4: Next we check the retention policy of backups.

[In RMAN prompt:]

code: show all;

As you can see the "RETENTION POLICY TO REDUNDANCY 1" means that after 1 day our backup will get obsolete. "BACKUP OPTIMIZATION OFF" means it is not being compressed, but even if we  compress it won't reduce the size much because it is a binary file.

Step 5: Now we want the expired backup to be deleted.

code: delete expired backup;

Now it will ask for confirmation type YES.

Step 6:  Now crosscheck the backups.

code: crosscheck backup;

code: list backup;

As you can see that no backups are there.

Step 7: Now we take full backup.

code: backup database plus archivelog;

Step 8: 

## How to take level 0 backup?
code: backup incremental level 0 database;

code: list backup;

## How to take level 1 backup?
code: backup incremental level 1 database;

## How to take cumulative backup?
code: backup incremental level 1 cumulative database;

## 