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