# Architecture Part 18

## Smon and Pmon

**Smon-** System Monitor is a mandatory background process. It is responsible for instance recovery and database consistency. Database will not run unless this process runs.

**Pmon-** Process Monitor it cleans up failed user process and release system resources or refreeze user resources. For example when a user connect a server process is generated, PGA is allocated, but suddenly the users abruptly leaves in the middle of process maybe due to some network problem, electricity problem, hardware issue, session issue, application issue, etc. So the resources that were allocated for this user like PGA, basically all the resources that the user was using. Now all this process and resources clean up responsibility falls on PMON, when a users suddenly or abruptly or accidentally logged out. This is done to prevent wastage of resources or memory because they could remain utilized for other users, because of one users faulty log off.

## How to find out how many process are running in our database.
code: ps -ef | grep prod

This shows how many processes are running in prod database. Also not that background process starts with no mount stage.

**If you want to search for background process for any other database then simply replace prod with the database name.**

**code:** ps -ef | grep {database name}

## What is instance recovery?
Ans: My Database is running and then suddenly due to power failure my Database crashed and shutdown. In this state there are many Dirty block in DB buffer cache that are left unwritten and redo entries in Redo log buffer cache. Now we start it up again. Then this SMON process comes into picture. It checks the redo log files, and find out how many committed statements are there in it and if those committed statements values are properly added in the Data blocks. It checks the the statements that are in redo log file with the values in undo.dbf database file, if there are committed statements in Redolog buffer cache then it roll forwards their value to data block from undo.dbf. If there are uncommitted statements that are in Redo log file, those statements will be rolled back. Instance recovery happens when we start up again after faulty shutdown. With the latest SCN it will update the control file and the header of data file.

When a database crashes due to a power failure, dirty blocks in the database buffer cache may not have been written to datafiles, even though redo information for those changes exists in the online redo log files.

When the database is started again, the SMON process performs instance recovery.

During instance recovery, SMON:

1. Rolls forward by reading the online redo log files and reapplies all changes (committed and uncommitted) to the datafiles to bring them to the latest SCN.

2. Rolls back uncommitted transactions using undo data to maintain database consistency.

After both phases complete, the database is opened in a consistent state.

## Define roll forwarding?
Ans: All statements that are committed in redo log file but those values are not added in the data blocks. Then those values are added in the data block this is roll forwarding. 

## What is the retention policy of undo.dbf?
Ans: Undo retention policy specifies the minimum amount of time (in seconds) that Oracle attempts to retain undo data in the undo tablespace (undo.dbf) before it can be overwritten. It retention policy varies from company to company some 1 day, some 3 days, etc. 

## 🧠 Why Undo Retention Is Important

**Ans:** Undo data is required for:

* Rolling back uncommitted transactions

* Read consistency

* Flashback Query

* Instance recovery (rollback phase)

## When does instance recovery happens and doesn't happen?
Ans: Instance recovery happens when a database crashes. It doesn't happen when we shutdown a database, if any type of shutdown happens then your database can perform instance recovery. Even if a database hangs up and automatically starts again then also your instance recovery won't happen. Instance recovery starts when we startup again.

## What is dedicated server and shared server?
Ans: If a user is using dedicated server then he is getting his own personal SGA and PGA space. If a number of user uses shared server then they are their SGA and PGA shared.

## When is a PGA is created and what does it contain?
PGA: Program Global area is created when a user connects to a database then for hat user a personal space is dedicated, which contains session variables. 

## What is session variables?
Ans: It is  temporary space where variables are stored. For example in a webpage we are filling out our contact details, after submitting them we are redirected to a new page and we see all the previous page details are there in the new page too. So whatever information we typed in previous page appear in the next page too because the information from the previous page is stored into a session variable in the background.

### Important Interview question: What is the location of UGA?
Ans: UGA- User Global Area. It also contains session variables, login info, PNSQL packages and, if we use dedicated server then UGA is under PGA and if we use shared server then UGA is under SGA.  

## Backup


<img width="865" height="532" alt="image" src="https://github.com/user-attachments/assets/5d77e5c0-f756-47b1-96ff-949d152c7ced" />

There are two types of backup- Physical backup and Logical Backup. Now Physical Backup is divided into two types- Cold Backup and Hot Backup.

**Cold Backup-** When our database is in shutdown mode, and we take backup by copying our files from one location to other. In industry we rarely take cold backup because it is very time consuming and we don't shutdown the database very often. For example taking a cold backup of a 10tb database is going take 12-14 hrs by copying and pasting all the files.

**Hot Backup-** It is taking our backup when our database is running. This hot backup is done via a use of a tool called **RMAN**. Full form of RMAN is Recovery Manager. 

## What is the difference between physical backup and logical backup?
**Ans:** In Physical Backup the data is backed up block by block. In logical backup the backup is taken in SQL query format.

Both of the backups are important and are equally used in industry.

## How much space will it consume to take a 10TB database backup using RMAN?
**Ans:** Almost 10 tb space will be occupied for the backup of 10 tb database, because we are taking backup in block by block format. 

## How much space will it consume to take a 10TB database backup using logical backup?
**Ans:** It will take almost 30 to 35% of the original database size. It is because the backup is taken in SQL format. SO in this backup only SQL statements remains.

## What is things we can take backup of as physical backup?
**Ans:** 

1.  Full Database 

2.  Individual Datafiles 

3.  Tablespace 

4.  Archive log 

### RMAN will only run if our database is in archive log mode. if it is not then RMAN backup will not work. Meaning the database should at least be in no mount state.

## What is things we can take backup of as logical backup?
**Ans:** 

1.  Full Database 

2.  Individual Schema

3.  Individual Tables 

4.  Individual Row 

## What is read in no mount ,mount state and open state?
**Ans:** 

In no mount state the spfiles or pfiles are read. Basically parameter files.
 
In mount state control files are read.

In open state data files are read.

## How to login to RMAN tool?
**Ans:** First make sure your database is open and running, or at least it is in no mount stare. Then in LINUX prompt type.

code: rman target /

<img width="1126" height="872" alt="image" src="https://github.com/user-attachments/assets/9f2064ff-866a-4792-881b-a5f115064a0d" />

## How to take backup of my database?

[In RMAN prompt]

code: backup database;

<img width="1594" height="527" alt="image" src="https://github.com/user-attachments/assets/4901b5e5-6f27-4a9d-9454-f2c30222651f" />


## How to check out our database size?
**Ans:**

## How to take individual data file backup like user datafile i.e. user01.dbf?
**Ans:** Check the number for user01.dbf file. It is generally 7.

<img width="1409" height="495" alt="image" src="https://github.com/user-attachments/assets/28449052-3b10-4f58-8dd7-f2215fd8d140" />

[In RMAN]

code: backup datafile 7;

<img width="1412" height="329" alt="image" src="https://github.com/user-attachments/assets/cc1affb5-5c06-4067-9103-d60bd7f27e5c" />

## Activity: Take the datafile backup, delete the data file and restore the data file from the backup.

Step 1: Take the datafile as backup. We are taking the backup of user01.dbf file.

[In RMAN]

code: backup datafile 7;

<img width="1412" height="329" alt="image" src="https://github.com/user-attachments/assets/682040e8-84c9-40a7-9c52-b58d93f35f58" />


Step 2: In a new terminal open the activity or alert log file location and start it.

code: cd /u01/app/oracle/diag/rdbms/prod/prod/trace/

code: tail -15f alert_prod.log

<img width="1922" height="631" alt="image" src="https://github.com/user-attachments/assets/af2d1bcd-5d08-4f0f-aead-3d047d8c012d" />

Step 3: Open a new terminal and go to data file location and delete the data file named users01.dbf.

code: cd /u01/app/oracle/oradata/PROD/

code: ls -rtl 

code: rm users01.dbf

<img width="937" height="602" alt="image" src="https://github.com/user-attachments/assets/f00a463b-81f7-4a1e-b34a-d2fb6afa643f" />

Step 4: Now we make a user in database, and make a table in the user and try to insert value in the table.

code: create user hari identified by oracle quota unlimited on users;

code: grant create session, create table to hari;

code: conn hari/oracle

code: 

create table t1
(
id number(3)
);

code: insert into t1 values(1);

<img width="1067" height="695" alt="image" src="https://github.com/user-attachments/assets/eeab14b7-3943-4a3c-96bf-fb058ba8a37d" />

The insert doesn't work because we don't have the users01.dbf data file. As you can see in the picture below.

<img width="741" height="329" alt="image" src="https://github.com/user-attachments/assets/120b3ea7-f870-4c44-aa85-f51b71a714c5" />

Step 5: Check the alert log file.

<img width="745" height="227" alt="image" src="https://github.com/user-attachments/assets/d83c367f-748e-4a41-b36d-4002cf0eda4a" />

As you can see it is showing the reason for error is there is no users01.dbf file.



Step 6: Now to restore the data file we have to offline it. 

[Note: How will we restore it, do we close the database just to restore a single data file and create inconvenience for all users connected to the database.]

[In SQL prompt as sys user]

code: alter database datafile 7 offline;

<img width="787" height="314" alt="image" src="https://github.com/user-attachments/assets/b59993da-c42d-4d99-af61-a1672490aa1f" />

Step 7:  Now we have to go to RMAN and recover and restore the single data file that is missing.

code: rman target /

code: restore datafile 7;

code: recover datafile 7;

<img width="1560" height="662" alt="image" src="https://github.com/user-attachments/assets/e0f45570-1526-4a58-823b-14191ef7cd7a" />

Step 8: Now we have to go back to SQL and alter database.

code: sqlplus / as sysdba

code: alter database datafile 7 online;

<img width="797" height="389" alt="image" src="https://github.com/user-attachments/assets/0a95462a-1b64-45db-b5ea-1734d42cbe33" />

Step 9: Now we check if the data file has been restored or not in data file location.

code: cd /u01/app/oracle/oradata/PROD/

code: ls -rtl 

<img width="723" height="547" alt="image" src="https://github.com/user-attachments/assets/b31a7200-47c3-43e3-a483-de694803e6c5" />

As you can see that the datafile which was not previously there "user01.dbf" is now here.

## Where is the backup stored?

code: cd /u01/app/oracle/fast_recovery_area/PROD/

code: cd backupset/

code: cd 2026_01_22/

<img width="1140" height="437" alt="image" src="https://github.com/user-attachments/assets/67e397a0-ea31-43b4-bdd8-e9dc4783264e" />

As you can see that we have two backups at the end of the picture. This backup only contains data file. Control file and spfile backups are in auto backup.

## How to check our data file number?
**Code:** col file_name for a40

**Code:** set line 100

**Code:** select file_id, file_name from dba_data_files;

<img width="717" height="566" alt="image" src="https://github.com/user-attachments/assets/9f1b3924-4e0f-4805-9f28-6565d9d8c65c" />


## Activity: Take the datafile backup of amazon01.dbf, delete the data file and restore the data file from the backup.

[As shown previously take the backup of amazon01.dbf file before you start executing he steps below.👇]

Step 1: Remove the amazon01.dbf file.

code: cd /u01/app/oracle/oradata/PROD/

code: ls -rtl 

code: rm amazon01.dbf  

<img width="791" height="105" alt="image" src="https://github.com/user-attachments/assets/eb57aa14-27cd-45ed-89f5-c7e7d9d69800" />

Step 2: Find the tablespace for amazon.

[In SQL prompt]

code: col tablespace_name for a20

code: select file_id, file_name, tablespace_name from dba_data_files;

<img width="1737" height="397" alt="image" src="https://github.com/user-attachments/assets/0b8868db-7874-46ac-a62a-f8b2a1fb094b" />

Step 3: Now create a new user.

code: create user neel identified by oracle default tablespace amazon quota unlimited on amazon; 

code: grant create session, create table to neel;

code: conn neel/oracle

Step 4: Go to alert log.

code: cd /u01/app/oracle/diag/rdbms/prod/prod/trace/

code: tail -15f alert_prod.log

Step 5: Create table and try to insert value.

code:

create table test
(
id number(3)
);

code: insert into test value(1);

<img width="1387" height="381" alt="image" src="https://github.com/user-attachments/assets/b2d5511b-2287-4e2e-a550-e75a62c2c67a" />

As you can see we are getting error.

Step 6: Now we connect to sys user.

code: conn / as sysdba

Step 7: Now we change the datafile state to offline and enter recovery manager (RMAN).

code: alter database datafile 9 offline;

code: !rman target / 

[Note: This **'!'** was used to exit SQL prompt. We can only enter RMAN through dollar prompt not SQL prompt.]

<img width="1531" height="590" alt="image" src="https://github.com/user-attachments/assets/9fbd845f-80f3-4749-8107-cd3540e4c583" />

Step 8: Now we recover and restore datafile.

code: restore datafile 9;

code: recover datafile 9;

<img width="1903" height="710" alt="image" src="https://github.com/user-attachments/assets/8eb3080f-1da1-4375-884e-90d66c98df09" />

<img width="983" height="394" alt="image" src="https://github.com/user-attachments/assets/e8903223-6d81-4744-bdd9-92c594537468" />

Step 8: Exit RMAN and alter database in SQL.

code: exit

code: alter database datafile 9 online; 

<img width="849" height="434" alt="image" src="https://github.com/user-attachments/assets/3f715df1-3a69-4914-8628-150371e2423f" />

Step 9:  Now we check if the datafile has been restored.

code: cd /u01/app/oracle/oradata/PROD/

code: ls -rtl 

<img width="1677" height="765" alt="image" src="https://github.com/user-attachments/assets/07fd1bbf-c07f-4b1e-bba4-e505c64b2f72" />

As you can see the clearly the date and time the new datafile is generated. 
