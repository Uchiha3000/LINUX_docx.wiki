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

**Hot Backup-** It is taking our backup when our database is running. This hot backup is done via a use of a tool called RMAN. Full form of RMAN is Recovery Manager.