# Architecture Interview Day 1

## 1. As a DBA, what do you understand by Database Architecture?

<img width="1762" height="729" alt="image" src="https://github.com/user-attachments/assets/0644692e-5245-463e-94cd-de09cabbd091" />

Ans: Oracle Database architecture is divided into 2 parts memory and physical files. Memory consists of instance which is divided into 2 parts: the SGA or Logical Area and the background process. 

Instance:-

  SGA: Share Pool, DB Buffer Cache, Java Pool, Stream Pool, Large Pool, Redo Log Buffer Cache. Share Pool includes: Data Dictonary, Library Cache, Optimiser.

  Background Process: SMON, PMON, DBWn, CKPT, LGWR, ARC

Physical file:-
 
 1. Data File
 
 2. Control File

 3. Redo Log file

## 2. What are the components of PGA?

Ans: PGA (Program Global Area) is a private memory area allocated for each server process.

Components of PGA:

**1. Session Memory**

Stores session variables and session information.

**2. SQL Area**

Stores bind variables and runtime information of SQL.

**3. SQL Work Area**

Used for sorting, hashing, bitmap merge, etc.

**4. Stack Space**

Stores process execution variables.

PGA is private to a process, unlike SGA which is shared.
 
## 3. What is SMON? 

Ans: SMON or System Monitor Process is a background process, responsible for instance recovery after failure or crash of the database, cleaning temporary segments, coalescing free space, and recovering transactions during startup.

## 4. What is the general size of a data block?

Ans: The general size of a datablock is 8kb. Other sizes include 2kb, 4kb, 16kb, and 32kb.

## 5. If a data block is of 8kb, then what will be the maximum size of its datafile, both small and big datafile?

Ans: 

A. Smallfile Tablespace

Maximum blocks = 4 million blocks (2²²)

Formula:

4194304×8KB=32GB

So:

Maximum smallfile datafile size = 32 GB
B. Bigfile Tablespace

Maximum blocks = 4 billion blocks (2³²)

Formula:

4294967296×8KB=32TB

So:

Maximum bigfile datafile size = 32 TB

## 6. Difference between small size tablespace and big size tablespace?

Ans: 

**Small size tablespace**

* Can contain multiple datafiles
* Maximum size is smaller
* Easier file management for small DBs
* Default tablespace type
* Max file size depends on block size

**Big size tablespace**

* Contains only one datafile
* Maximum size is very large
* Suitable for VLDB (Very Large Databases)
* Must be explicitly created
* Supports huge single file


## 7. What is the maximum number of data files in a tablespace?

Smallfile Tablespace
* Maximum datafiles = 1022

Bigfile Tablespace
* Maximum datafiles = 1

Maximum number of datafile depends on control file. Check the maximum number of datafile via this code:-

```
show parameter db_files;
```

<img width="974" height="95" alt="WhatsApp Image 2026-10-09 at 1 46 19 PM" src="https://github.com/user-attachments/assets/c5d49206-0875-4bbf-9ff6-d0f1696a84b8" />

## 8. What is the default maximum number of data files that can be created in a tablespace?

Ans: By default a smallfile tablespace can have up to 200 datafiles. Oracle uses smallfile tablespaces by default.

### How to check the default maximum number of data files that can be created in a tablespace?

code:
```
show parameter db_files;
```

<img width="974" height="95" alt="WhatsApp Image 2026-10-09 at 1 46 19 PM" src="https://github.com/user-attachments/assets/c5d49206-0875-4bbf-9ff6-d0f1696a84b8" />

## 9. What is log writer (LGWR)?

Ans: LGWR or Log writer is a background process. It writes the log from Redo Log Buffer Cache to the Redo Log file. It writes during the commit statement, and every 3 seconds, and when redo log  buffer is 1/3 full.

## 10. What is CKPT?

Ans: It is a background process. It stands for checkpoint. It updates checkpoint information in the datafile header and the control file header. It signals the lazy writer DBWn to update the data blocks in the Datafile from the Dirty blocks in the DB buffer cache. 

## 11. What are the types of CKPT?

Ans: There are two types of CKPT:-
    
     * Full Checkpoint
     * Incremental Checkpoint

## 12. What is the difference between Full Checkpoint and Incremental Checkpoint?

Ans: 

**Full Checkpoint**

* Writes all dirty buffers to disk
* Happens during shutdown/startup/log switch
* More I/O activity
* Slower
* Recovery time is reduced significantly

**Incremental Checkpoint**

* Writes only selected dirty buffers
* Happens continuously in background
* Less I/O activity
* Faster
* Maintains fast recovery gradually

## Why do we need 3 groups in Redo Logs?

**Ans:** This is very simple: suppose the system has written in group 1 and now it has no space left in it. So the system will write in group 2, making group 1 state active, as now the contents of this group are being archived while group 2 becomes current as the system is writing in group 2. Now suppose before all the contents of group 1 can be archived, group 2 finishes its writing and now needs group 1 to write new query statements from the Redo Log Buffer Cache. So it would erase the old data, making the Archive process incomplete for group 1. That is why we need 3 groups, as after group 2 is written, the system can then log switch to group 3 instead of group 1. Giving group 1 time to finish archiving all its content.  

## How to check Database size and FRA size? Dba_data_files

**Ans:**

For Database size:

code: 
```
SELECT ROUND(SUM(bytes)/1024/1024/1024, 2) AS size_gb FROM dba_data_files;
```

<img width="745" height="117" alt="image" src="https://github.com/user-attachments/assets/9c502498-f78d-4b23-a027-7badce4df37d" />

For FRA size:

code: 
```
select name, space_used/1024/1024/1024 as "Size in GB" from v$recovery_file_dest;
```

<img width="793" height="151" alt="image" src="https://github.com/user-attachments/assets/b3759414-bbef-42a3-9ff7-21ca0c15ae2d" />

## How to check default temp tablespace?

**Ans:** There are two views to check the temp tablespace:  dba_temp_files & database_properties

code:
```
select file_name, tablespace_name, bytes/1024/1024 as "Size in MB" from dba_temp_files;
```

code:
```
SELECT property_name, property_value
FROM database_properties
WHERE property_name = 'DEFAULT_TEMP_TABLESPACE';
```

<img width="877" height="127" alt="image" src="https://github.com/user-attachments/assets/0cb30233-709f-48d8-9d83-206e802f3f77" />

<img width="625" height="197" alt="image" src="https://github.com/user-attachments/assets/5d964641-ee2c-4dfb-9ee4-9aa50fd572cb" />

## What does the library cache contain?

**Ans:** It stores shared SQL areas with their execution plans and compiled PL/SQL, which is what makes a soft parse possible.

## What is the difference between sys and system user?

**Ans:** SYS owns the dictionary and can start, stop and recover the database. SYSTEM is an ordinary DBA account. I use SYSTEM for daily admin and SYS only when SYSDBA is required. 

## What is the use of password file?

**Ans:** It contains sysdba users password. It is used for remote login.

## When does DBWn write?

**Ans:** DBWn writes dirty buffers to the datafiles when:

* A checkpoint occurs (full or incremental).
* The cache needs free buffers.
* The number of dirty buffers reaches a threshold.
* Its timeout (about 3 seconds) expires.
* A tablespace goes offline or read-only, or an online backup begins.
* A table is dropped or truncated, or the database shuts down cleanly.

## What does alert log file contain?

**Ans:** A time-ordered record of significant database events:

* Startup and shutdown messages, and the non-default parameters
* ORA- errors (with pointers to trace files)
* ALTER SYSTEM / ALTER DATABASE commands
* Log switches, checkpoints and archiving
* Datafile, tablespace and redo log changes
* Backup, recovery and instance recovery messages

## What does CKPT information contain?

**Ans:** Checkpoint information mainly consists of SCN (System Change Number), Log Sequence Number, Log Switch number, CKPT time and position, Redo byte address. 

## In which database state does Instance recovery happens?

**Ans:** It happens between the startup mount and open state.

## What is the location of control file?

**Ans:** To know the location of control file we can check the parameter.

```
show parameter control_files
```

## During oracle Installation , what is the use of the script ‘[root.sh](http://root.sh/)’?

**Ans:** root.sh completes the Oracle installation tasks that require root privileges. It sets the necessary file permissions, copies Oracle environment scripts to system directories, creates /etc/oratab, and configures Oracle services when installing Grid Infrastructure.

## What is PMON? Give any 2 uses?

**Ans:** PMON (Process Monitor) is a mandatory Oracle Database background process that monitors database processes and cleans up after failed sessions.

* Session & lock cleanup: Rolls back uncommitted changes, releases locks, and frees memory when a client disconnects abnormally or a server process dies.
* Dynamic listener registration: Periodically registers the instance SID, service names, and load information with the Oracle Net listener so remote clients can connect.

## What is Listener?

**Ans:** In instance, in server there is a process known as listener. It waits for a user to come and when user arrives it asks the user where he wants to connect in the Database, like table, user, etc. Then it connects the user there. After doing its job it waits for the next user. It basically connects the user process with the sever process.

For example, if we want to talk to a person named Dhanraj who is working in xyz company. We call xyz company and the receptionist picks up the call and connects us to Dhanraj. Then she leaves and listens to others call. The receptionist here is Listener.

## What is Optimiser?
## What is execution plan?

**Ans:** It is a plan that is used for the execution of SQL statements.

# Architecture Interview Day 2

## 1. What are the types of locks?

Ans: Oracle mainly has two types of locks:

1. Shared Lock

A Shared Lock allows multiple users to read the same data simultaneously, but it prevents other users from modifying the data until the lock is released.

2. Exclusive Lock

An Exclusive Lock allows only one user to modify the data at a time. Other users cannot modify the same data until the transaction is committed or rolled back.

Oracle also uses:

* Row-level locks
* Table-level locks

to maintain data consistency and concurrency control.

## 2. What is a deadlock?

Ans: Suppose User 1 updates Employee 101 and does not commit, while User 2 updates Employee 102 and also does not commit. Now if User 1 tries to update Employee 102 and User 2 tries to update Employee 101, both users will wait for each other’s locks to be released. This situation is called a deadlock.

The ways to resolve a deadlock are:-

1. Each user should commit the transactions.

2. Deadlock is usually resolved by the oracle. Oracle automatically detects a deadlock and resolves it by rolling back one of the transactions automatically.

3. Rolling back removes the uncommitted changes and releases the locks.

4. Access tables and rows in the same order in all transactions to avoid deadlocks.
 
## 3. What are the shutdown modes?

Ans: There are 4 types of shutdown modes:-

* Shutdown normal
* Shutdown transactional
* Shutdown abort
* Shutdown immediate

## 4. What is rollback and roll forward?

Ans:

Roll Forward is the recovery process in which Oracle reapplies committed changes from the Redo Log Files to the Data Files after a database crash. It ensures that committed transactions are recovered and no committed data is lost.

Rollback is the process of undoing uncommitted transactions using Undo data stored in the `undo01.dbf` file. During instance recovery, Oracle uses the undo information from the Undo Tablespace (`undo01.dbf`) to remove incomplete changes and bring the database back to a consistent state.


## 5. What is Log Writer (LGWR)?

Ans: It is a background process. It is responsible for writing redo log entries from Redo log Buffer Cache to Redo log Files. It works under these conditions:-

* It writes the redo information during COMMIT operations.
* After every 3 seconds.
* When one-third of the Redo Log Buffer becomes full. 
* When the Redo log buffer size reaches 1 MB.

## 6. Where do we get the SCN number?

Ans: It is generated every nanosecond automatically by Oracle. Whenever a transaction is commited the SCN number gets attached to it. 

## 7. How does Oracle identify committed and non-committed statements?

Ans: Oracle identifies committed and uncommitted statements using Redo Log Files, Undo Data, and SCN (System Change Number).

* When a user commits a transaction, Oracle assigns an SCN number to that transaction and writes the commit information into the Redo Log Files. This indicates that the transaction is committed.

* If a transaction does not have a COMMIT record or SCN in the Redo Log Files, Oracle treats it as uncommitted and uses Undo data to roll back the changes during recovery.


## 8. What is Instance Recovery?

Ans: Instance Recovery is the automatic process performed by Oracle after an abnormal shutdown or database crash to bring the database back to a consistent state. During instance recovery, Oracle uses Redo Log Files to recover committed transactions (roll forward) and Undo data to remove uncommitted transactions (rollback). This recovery process is mainly handled by the SMON (System Monitor) background process.


## 9. What is Undo Read Consistency?

Ans: If the default salary of employee 101 is 5000, then a user puts a query **"Update employees set salary=25000 where employee_id= 101;"** but doesn't commit it. Now the salary for employee 101 will still show 5000 instead of 25000. This process is known as undo read consistency.

Undo Read Consistency is an Oracle mechanism that allows users to see only committed data even when another user is modifying the same data. Oracle uses Undo data stored in the Undo Tablespace (undo01.dbf) to provide the previous committed version of the data until the transaction is committed.

## 10. What are the contents of a control file?

Ans: A Control File contains important metadata about the Oracle database. It stores information such as:

* Database name and creation time
* Datafile names and locations
* Redo Log File names and locations
* Checkpoint information: SCN number, Log sequence number, Log switch number, Redo byte address, SCN number, Checkpoint time, and position 
* Archive log history
* Backup and recovery information
* Timestamp information of the database

The Control File is essential for database startup, recovery, and overall database management.

## What are the contents of pfile?

Ans: It contains db_name, sga size, audit file location, control file location, fast recovery area location, fast recovery area size, etc.

## 11. What is the purpose of redo log files?

Ans: Redo Log Files are used to store all changes made to the database before they are written permanently to the Data Files. Their main purpose is to help Oracle recover committed transactions during instance recovery or database crash recovery. Redo Log Files ensure data durability, transaction consistency, and prevent loss of committed data in case of system failure.

## 12. Difference between shutdown immediate and shutdown transactional?

Ans:

**Shutdown Immediate**

In Shutdown Immediate mode, Oracle immediately disconnects all users and rolls back any uncommitted transactions before shutting down the database.
```
SHUTDOWN IMMEDIATE;
```

**Shutdown Transactional**

In Shutdown Transactional mode, Oracle waits for all active transactions to complete successfully before shutting down the database. No new transactions are allowed during this time.
```
SHUTDOWN TRANSACTIONAL;
```

## What is Library Cache Hit and Miss?

_**Library Cache Hit**_

A Library Cache Hit occurs when Oracle finds the required SQL statement and its execution plan already present in the Library Cache of the Shared Pool. In this case, Oracle reuses the existing execution plan, which improves performance and reduces parsing time.

---

_**Library Cache Miss**_

A Library Cache Miss occurs when the required SQL statement is not found in the Library Cache. Oracle must then parse the SQL statement again, create a new execution plan, and store it in the Library Cache, which increases processing time and memory usage.

---

 Interview-Friendly Summary

 If Oracle finds the SQL statement in the Library Cache, it is called a Library Cache Hit. If Oracle does not find it and has to parse the SQL again, it is called a Library Cache Miss.


# Architecture Interview Day 3

## What is MMON?

Ans: It is a background process named Managability Monitor. It takes snapshot of database which are then stored in the sysaux tablespace. Automatic Workload Repository (AWR) is also generated by this background process.

## What is UGA?

Ans: UGA stands for User Global Area. It is also a part of PGA. It is a memory area that stores session-specific information such as login information, session variables, and cursor state for a user session. In a dedicated server environment, UGA resides inside the PGA, while in a shared server environment, it resides in the SGA.

## What is the difference between UGA and PGA?

**Ans:** UGA is a part of PGA when the server process is dedicated, and when the server process is shared, UGA is created inside the SGA in the large pool. It contains user state, session IDs, and cursor information.  

PGA (Private Global Area or a Program Global Area) that consists of session memory, run area, SQL work area. Sorting area, hash area, and bitmap area.

**_Remember in this difference the thing to focus on is the purpose of UGA & PGA. So instead of focusing on the components of both, we need to focus on their location and use_**

UGA stands for **User Global Area**, and PGA stands for **Private Global Area**. As the name suggests, UGA contains user or session related information such as login information, session variables, and cursor state for a user session. While PGA contains session memory, run area, SQL work area, Hash area, Sorting area and Bitmap area. UGA is a part of PGA when the server process is dedicated, and when the server process is shared, UGA is created inside the SGA in the large pool.

## Why do we call Database Writer as DBWn, where does this n comes from?

Ans: The "n" in DBWn means n number of process, like DBW1, DBW2, DBW3,......,DBWn.

## What is CKPT?

Ans: It is a background process. It stands for checkpoint. It updates checkpoint information in the datafile header and the control file header. It signals the lazy writer DBWn to update the data blocks in the Datafile from the Dirty blocks in the DB buffer cache. 

## What is CKPT information?

Ans: Checkpoint information mainly consists of SCN (System Change Number), Log Sequence Number, Log Switch number, CKPT time and position, Redo byte address. 

## What is SMON?

Ans: SMON or System Monitor Process is a background process, responsible for instance recovery after failure or crash of the database, cleaning temporary segments, coalescing free space, and recovering transactions during startup.
 
## What is Instance Recovery?

Ans:  Instance Recovery is the automatic process performed by Oracle after an abnormal shutdown or database crash to bring the database back to a consistent state. During instance recovery, Oracle uses Redo Log Files to recover committed transactions (roll forward) and Undo data to remove uncommitted transactions (rollback). This recovery process is mainly handled by the SMON (System Monitor) background process.

## What is control file made of?

Ans: A control file contains metadata about the database, including:

* Database name
* Datafile names and locations
* Redo log file information
* Checkpoint information
* SCN information
* Archive log history
* Backup and recovery information

The control file is essential for database startup and recovery.

## What is backup repository?

**Ans:** A Backup Repository is a designated storage location where backup copies of data are securely kept and managed. It acts as the central warehouse for your restore points, whether they are database backups, virtual machine images, or physical server files.

## What is the use of temp datafile?

**Ans:** In an Oracle Database, 1000 of queries are being sorted per minute. When SGA doesn't have enough space to hanle them then PGA is used for sorting the queries. When PGA doesn't have enough space then temp01.dbf datafile is used.

## What if temp datafile is not present and there is not enough space in PGA?

**Ans:** Then system tablespace works on behalf of temp data file.

# Architecture Interview Day 4

## What is the difference between users and schema?

**Ans:**

A user is a database account used to log in to the Oracle database. A user is created using the CREATE USER command and is authenticated with a username and password. Users are granted privileges and roles to perform operations in the database.

code:
```
CREATE USER dhanraj IDENTIFIED BY oracle;
```

A schema is a storage for user, where objects owned by user are stored. When a user is created, Oracle automatically creates a schema with the same name as the user. The schema becomes populated as the user creates database objects. If HR user creates employees table and departments table. Then this tables which are objects will belong to HR schema.

## What are the types of privilege?

**Ans:** There are two types of privilege:-

System Privilege: System privileges allow a user to perform database-level operations.

code: grant create session to dhanraj;

Object Privilege: Object privileges allow a user to perform specific operations on another user's database objects, such as tables, views, sequences, or procedures.

code: grant select, insert, update on hr.employees to dhanraj;

## What is the code that a sys user gives to Dhanraj user to give system privilege to other user?

code: grant create session to dhanraj with admin option;

## What is the code that a sys user gives to Dhanraj user to give object privilege to other user?

code: grant select, insert, update on hr.employees to dhanraj with grant option;

## If sys user gives Akash user system privilege and object privileges with admin option and grant option, then Akash user gives those privileges to other users. Now if sys user revokes both system and object privileges from Akash user, then will the other users still have the privileges that were given by Akash users?

**Ans:** System privilege given by Akash user to other user will remain, but object privileges will be revoked from other users too. 

## What is a profile?

**Ans:** It is a set of rules that controls a user's password and database resource usage.

OR, A profile is a collection of password policies and resource limits assigned to users.(best for interview)

## What are the types of profiles?

**Ans:** They are Default and Manually

## What is grace time?

**Ans:** It defines a password grace time, suppose a password has been same for 180 days it will give you 7 days of grace time to change your old password to a new one. If you fail to change your password within that time then your system will get locked.

## What is password verify function?

**Ans:** We can set conditions of good or strong password like a password should have a special character and it should be no less than 8 letters long. As a dba we can use this resource to set conditions on users password, so that user id forced to make a strong password.

## How to start password verify function?

**Ans:**

Step 1: Enable the Password Verify Function

Oracle provides built-in password verify functions (such as ORA12C_STRONG_VERIFY_FUNCTION in 12c/19c). Assign one to a profile:

code:
```
ALTER PROFILE DEFAULT
LIMIT PASSWORD_VERIFY_FUNCTION ora12c_strong_verify_function;
```

Or create your own profile:
code:
```
CREATE PROFILE secure_profile
LIMIT
PASSWORD_VERIFY_FUNCTION ora12c_strong_verify_function;
```
Step 2: Assign the Profile to a User

code:
```
ALTER USER akash PROFILE secure_profile;
```
Now the user AKASH must choose passwords that satisfy the rules defined by the verify function.

Step 3: Verify the Profile

code:
```
SELECT profile, resource_name, limit
FROM dba_profiles
WHERE resource_name = 'PASSWORD_VERIFY_FUNCTION';
```

## What is role?

**Ans:**  A role in SQL is a collection of privileges that can be granted to users or other roles to simplify privilege management.

## How to create a password verified role?

**Code:**
```
create role Akash identified by oracle
```

"identified by" this statement sets the password for the role named Akash. The password for Akash role is oracle.

## Difference between shutdown transactional and shutdown immediate?

<img width="1533" height="585" alt="image" src="https://github.com/user-attachments/assets/cc943b87-a2cc-4972-8409-85ade331b1b2" />

## What is the difference between SID and DB name?

**Ans:** SID (System Identifier) is the unique name of an Oracle instance, which consists of the SGA and background processes. DB_NAME is the name of the Oracle database, which consists of the physical files such as datafiles, control files, and redo log files. In a single glance both can look the same but multiple instances name or SID can be used to connect to a single database. 

## What is the difference between listener.ora and tnsnames.ora?

**Ans:** 

Listener.ora: It contains the information of listener. This file is present in server. So that client can aceess the server through listener.

Tnsname.ora: It contains data about the tns. This file is present in both the client side and server side. It is necessary because client wants to connect to server and for that we need this file, and sometimes the server might want access to client side. 
 
## What is the difference between oracle base and oracle home?

**Ans:** Oracle Base is the top-level directory that serves as the common root for all Oracle software installations and database-related files on a server. Oracle Home is the directory where a specific version of Oracle Database software is installed. One Oracle Base can contain multiple Oracle Homes, each representing a different Oracle version or installation. 

For example: 

* **_Oracle Base=_** **/u01/app/oracle/**
* **_Oracle Home=_** **/u01/app/oracle/product/19.0.0/dbhome_1/**, **/u01/app/oracle/product/12.0.0/dbhome_1/**

## What is Redo Byte Address?

**Ans:** Redo Byte Address (RBA) is the unique physical location of a redo record within the redo log files. Oracle uses the Redo Byte Address to identify and locate redo information during instance recovery and media recovery.

## What is Undo Read Consistency?

**Ans:** Undo Read Consistency is an Oracle mechanism that allows users to view the last committed version of data while another transaction is modifying it. Oracle uses undo data to reconstruct the old version of the data, ensuring consistent query results.

For example, user a updates the salary of employee 102 from 500 to 5000, using the code **"UPDATE employees SET salary = 5000 WHERE employee_id = 102;"** but doesn't commit it, now user b check the salary of employee 102 he will see the salary is 500 not 5000, since user a hasn't performed commit. This is undo read consistency.

## How to check old values from undo read consistency?

**Ans:** Oracle automatically retrieves old committed values from the Undo Tablespace using undo records. DBAs can monitor undo usage through views such as V$UNDOSTAT and V$TRANSACTION, but users do not manually retrieve old values for read consistency.

code:
```
SELECT * FROM V$UNDOSTAT;
```

code:
```
SELECT * FROM V$TRANSACTION;
```

## What is undo retention policy?

**Ans:** Undo Retention is the amount of time, in seconds, that Oracle attempts to retain undo data before it can be overwritten. It helps provide read consistency and supports Flashback operations.

## How to set undo retention policy?

**Ans:** 

code:
```
ALTER SYSTEM SET UNDO_RETENTION = 1800 SCOPE=BOTH;
```

## What is deadlock?

**Ans:** Suppose User 1 updates Employee 101 and does not commit, while User 2 updates Employee 102 and also does not commit. Now if User 1 tries to update Employee 102 and User 2 tries to update Employee 101, both users will wait for each other’s locks to be released. This situation is called a deadlock.

The ways to resolve a deadlock are:-

1. Each user should commit the transactions.

2. Deadlock is usually resolved by the oracle. Oracle automatically detects a deadlock and resolves it by rolling back one of the transactions automatically.

3. Rolling back removes the uncommitted changes and releases the locks.

4. Access tables and rows in the same order in all transactions to avoid deadlocks.

# Interview Day 5

## How to check in which instance I am now logged in?

code:
```
select instance_ name, host_name, status from v$instance;
```

## What is the difference between restore and recovery?

**Ans:** Restore is applying the backup, after the back whatever the transactions are stored in the archive log so we recover it. There are 2 types incomplete and complete recovery.

Suppose we took a backup at 8 am in the morning, so everything is backed up till 8 am. Now at 10am our database crashed. So we restore the database from the backup file. So our database is recovered till 8am. This is restore.

Now, from 8 am to 10 am all the transactions are still missing so we recover them from archive log as the previous transactions are stored in the archive log. This is recovery. 


## What is an RMAN retention policy?

**Ans:** RMAN retention policy tells RMAN how long backups should be considered necessary for recovery.

## What is undo read consistency?

**Ans:** If the default salary of employee 101 is 5000, then a user puts a query **"Update employees set salary=25000 where employee_id= 101;"** but doesn't commit it. Now the salary for employee 101 will still show 5000 instead of 25000. This process is known as undo read consistency.

Undo Read Consistency is an Oracle mechanism that allows users to see only committed data even when another user is modifying the same data. Oracle uses Undo data stored in the Undo Tablespace (undo01.dbf) to provide the previous committed version of the data until the transaction is committed.

## How to generate the AWR report?

Go to the admin directory. 

code:
```
cd $ORACLE_HOME/rdbms/admin/
```
Next enter SQL prompt then and run awrrpt.sql

code:
```
@awrrpt.sql
```

## How to generate the sql tuning advisory report?

Go to the admin directory. 

code:
```
cd $ORACLE_HOME/rdbms/admin/
```
Next enter SQL prompt then and run sqltrpt.sql

code:
```
@sqltrpt.sql
```

## What is **ORA-01555: snapshot too old error**?

**Ans:** Suppose User A is performing a long-running SELECT query. Now User B updates the rows that are being accessed by User A's query and commits the changes before User A's query finishes. User A's query still needs the old versions of those rows for read consistency. These old versions are maintained in UNDO. If the required UNDO information is overwritten or reused before User A needs it, Oracle cannot find the old version and raises ORA-01555: snapshot too old.

```
User A
  │
  └── Long-running SELECT
          │
          ▼
User B ── UPDATE + COMMIT
          │
          ▼
Old row version → UNDO
          │
          ▼
UNDO overwritten/reused
          │
          ▼
User A needs old version
          │
          ▼
Old version unavailable
          │
          ▼
ORA-01555: SNAPSHOT TOO OLD
```

## How to check temp tablespace by default?

**code:** 

```
SELECT property_name, property_value
FROM database_properties
WHERE property_name = 'DEFAULT_TEMP_TABLESPACE';
```

## How to set a newly created temp tablespace and set it to default?

Create a new temp tablespace and file.

code:
```
create temporary tablespace temp02 tempfile '/u01/app/oracle/oradata/PROD/temp02.dbf' size 200M autoextend on;
```

Now make it the default.

code:
```
alter database default temporary tablespace temp02;
```


<img width="1140" height="417" alt="image" src="https://github.com/user-attachments/assets/1c3c46e6-ced6-4501-b87e-11e83d9c87f3" />

## How to set a newly created undo tablespace and set it to default?

Create a new undo tablespace and file.

code:
```
create undo tablespace undotbs2 datafile '/u01/app/oracle/oradata/PROD/undotbs02.dbf' size 300M autoextend on next 10M;
```

Now make it the default.

code:
```
alter system set undo_tablespace=undotbs2 scope=both;
```

Now to check which undo tbale the system is using.

code:
```
SHOW PARAMETER undo_tablespace;
```

<img width="1296" height="500" alt="image" src="https://github.com/user-attachments/assets/05d435f5-f827-4579-b255-d47400939e88" />

## How to check how many users I have in my DB?

code:
```
SELECT COUNT(*) FROM dba_users;
```

## How to check if any user account is locked or not?

code:
```
SELECT username, account_status, lock_date, expiry_date 
FROM dba_users 
WHERE account_status LIKE '%LOCKED%';
```

## What is the difference between an account getting locked and expired? What is the solution?

**Ans:** 

An account becomes LOCKED when Oracle prevents the user from logging in after the user has failed to provide the correct password a number of times. FAILED_LOGIN_ATTEMPTS gets to decide after how many times will the account of user get locked.
 
An account becomes EXPIRED when the user's password has exceeded the password lifetime defined by the profile.

## Where will the users name and password be stored in which tablespace? And Why?

**Ans:** System tablespace because it contains data dictonary, which contains metadata about all database objects, privileges, and security accounts.

## Suppose your tablespace is 90% full what will you do?

**Ans:**

* First, check the tablespace and data file size.

* Then resize the datafile or add a new data file.

## What is the command to add a datafile?

code:
```
ALTER TABLESPACE tablespace_name ADD DATAFILE '/u01/app/oracle/oradata/PROD/datafile02.dbf' SIZE 500M AUTOEXTEND ON NEXT 50M MAXSIZE 10G;
```
## What is the command to resize a datafile?

code:
```
ALTER DATABASE DATAFILE '/u01/app/oracle/oradata/PROD/datafile01.dbf' RESIZE 2G;
```
## How to check the size of the datafile?

code:
```
SELECT file_name, tablespace_name, bytes/1024/1024 AS size_mb, autoextensible 
FROM dba_data_files;
```

## What is the difference between a datafile and a tablespace?

Tablespace (Logical Layer): A logical container used inside Oracle to group database objects (like tables and indexes).

Datafile (Physical Layer): An actual file on the host operating system disk (e.g., .dbf) that stores the physical data for a tablespace. One tablespace can consist of one or more physical datafiles.

## How many data files can we add in our database? How to check?

Oracle supports up to 65,534 datafiles theoretically, but the maximum allowed for your running database is capped by the DB_FILES parameter.

code:
```
SHOW PARAMETER db_files;
```
## What is the difference between drop, delete and truncate?

| Feature | DELETE | TRUNCATE | DROP |
| :--- | :--- | :--- | :--- |
| **Command Category** | DML (Data Manipulation Language) | DDL (Data Definition Language) | DDL (Data Definition Language) |
| **Operation** | Removes specific rows based on a `WHERE` clause. | Removes **all** rows from a table instantly. | Removes the entire table structure, data, and metadata. |
| **Rollback / Undo** | Can be rolled back (`ROLLBACK`). Generates undo data. | Cannot be rolled back (implicit `COMMIT`). Minimal undo. | Cannot be rolled back (implicit `COMMIT`). |
| **High Water Mark (HWM)** | Keeps the High Water Mark intact (does not free space). | Resets the High Water Mark and frees allocated space. | Releases all allocated disk space back to the tablespace. |
| **Triggers** | Fires row-level and statement-level triggers. | Does not fire table triggers. | Does not fire table triggers. |


# Interview day 8

## What is the difference between listener.ora and tnsnames.ora file?

## What is index?

**Ans:** Index basically helps improve query performance, making it faster. Instead of scanning the full table, it scans the particular indexes that is why the query retrieval gets faster. 

## How to check the type of index?

code:
```
select index_name, index_type from dba_indexes;
```

## How to check which index is set in which column?

code:
```
SELECT index_name, table_name, column_name, column_position FROM dba_ind_columns;
```

## Explain the steps of manual DB creation?

**Ans:**

1. First, connect to the Oracle Linux server and check the existing databases using /etc/oratab.

1. Add an new sid for the new database in /etc/oratab with the appropriate ORACLE_HOME, for example we are adding "amazon:/u01/app/oracle/product/19.0.0/dbhome_1:N".

1. Now go to the dbs directory and copy and rename the previous pfile location from initprod.ora to initamazon.ora.

1. Now we edit inside the pfile making changing every "prod" and "PROD" to "amazon" and "AMAZON"

1. After this, open another prompt and create the control file and audit file destination location from the pfile.

1. Next we save and close the pfile and set the environment and create a password file. 

 code:
 ```
 orapwd file=$ORACLE_HOME/dbs/orapwamazon password=Welcome#123 entries=5 force=y
 ```

7. After checking if the password file is created or not we enter into SQL prompt using the password from the password file.

8. Now we start the DB into nomount state.

9. Then we create and run a sql script file.

10. After that script file we will  run catloc.sql and catproc.sql file.

 code:
 ```
 @$ORACLE_HOME/rdbms/admin/catalog.sql
 ```

 code:
 ```
 @?/rdbms/admin/catproc.sql
 ```

 11. Finally our DB creation is complete. 

## What is the use of the catlog.sql and catproc.sql file?

**Ans:** After creating the database manually, we run catalog.sql and catproc.sql. catalog.sql creates the required Oracle data dictionary and catalog objects, while catproc.sql installs the required PL/SQL components and packages.

## When is control file created during manual Database creation?


# Interview day 9

## Which background process works during EXPDP and IMPDP?

**Ans:** The two background process that wokrs during EXPDP and IMPDP are Data Pump Worker and Data Pump Master.

## What metadata is stored in system data file?

**Ans:** They are Username, password, and database object type.
 
## In which modes will v$ and dba views works?

**Ans:** V$ views work in the mounted and open state of the database, while DBA views work only in open state of the database. This happens because they draw data from different sources. V$ or dynamic views are made up of the memory or SGA and control file, while  dba or static view, draws  data from Data file, which is only accessible when the Database is in open mode. 

## When the database starts, what processes start, or how does a database start?

**Ans:** An Oracle database starts sequentially across three phases: NOMOUNT, MOUNT, and OPEN. In NOMOUNT, Oracle reads the parameter file (spfile), allocates the System Global Area (SGA) in memory, and spawns core background processes like PMON, SMON, DBWn, LGWR, and CKPT. In MOUNT, the instance locates and opens the control files to read the physical structure of datafiles and redo logs, spawning ARCn if running in ARCHIVELOG mode. Finally, in OPEN, Oracle opens all datafiles and online redo logs, uses SMON to perform instance recovery if Checkpoint SCNs mismatch, starts background job execution processes like CJQ0, and accepts user connections.

<img width="892" height="241" alt="image" src="https://github.com/user-attachments/assets/f34edb78-bf77-45e0-abfe-b12a845da8c7" />

## If one of our control file is missing, what steps will we take to restore it in the running database state?

**Step 1:** We must find out our DBID, it will be later used.

SQL
```
SELECT dbid FROM v$database;
```

<img width="378" height="102" alt="image" src="https://github.com/user-attachments/assets/245fa559-56b6-4fd1-911a-3b2c686ed389" />

**Step 2:** Shut down the database using shutdown abort and start the instance in NOMOUNT mode since the control file is missing.

SQL
```
shu abort
```

SQL
```
STARTUP NOMOUNT;
```

<img width="425" height="277" alt="image" src="https://github.com/user-attachments/assets/a4da61de-057e-4b5e-a351-cbae6a0a5822" />

**Step 3:** Now we set DBID and restore the control file using autobackup in RMAN. 

SQL
```
!rman target /
```

RMAN
```
set dbid 650611688;
```

RMAN
```
RESTORE CONTROLFILE FROM '/u01/app/oracle/fast_recovery_area/PROD/autobackup/2026_10_08/o1_mf_s_1246106495_odgjk7vf_.bkp';
```
_**OR**_ 

RMAN 
```
RESTORE CONTROLFILE FROM AUTOBACKUP;
```

<img width="1215" height="304" alt="image" src="https://github.com/user-attachments/assets/0144fa19-a536-4ac9-9ca8-e214ae2290db" />

**Step 4:** Now we take the database to mount state.

RMAN
```
alter database mount;
```
<img width="297" height="92" alt="image" src="https://github.com/user-attachments/assets/182bc867-37c8-4174-9f0d-a52f616ebab4" />

**Step 5:** Now we recover the database.

RMAN 
```
RECOVER DATABASE;
```

<img width="941" height="577" alt="image" src="https://github.com/user-attachments/assets/72c2641c-f039-42bf-a665-d2df5a903da8" />

**Step 6:** Now we open the database with reset logs;

RMAN
```
ALTER DATABASE OPEN RESETLOGS;
```

<img width="373" height="103" alt="image" src="https://github.com/user-attachments/assets/25b04e52-6411-469c-b077-cd148bbb01aa" />

**Step 7:** Now we shutdown and startup the database to check if there is any problems. If there is no problems then we can guess that control file was successfully recovered from backup.

<img width="459" height="360" alt="image" src="https://github.com/user-attachments/assets/90b67b12-c555-46c9-a7a0-1fedc826671d" />

## In the above situation why do we use SHUTDOWN ABORT and not SHUTDOWN IMMEDIATE?

**Ans:** During SHUTDOWN IMMEDIATE, Oracle executes a clean checkpoint. The CKPT background process must update the current System Change Number (SCN) and checkpoint progress across every single control file listed in the control_files parameter. But since our control file is missing, we will encounter an error, and that is why we must use SHUTDOWN ABORT here. 

## How to create a profile and how to check the profile resources?

**Ans:** To check all profile resources, we use the following code.

code:
```
select PROFILE, RESOURCE_NAME, RESOURCE_TYPE, LIMIT from dba_profiles where profile like 'DEFAULT';
```

<img width="1037" height="647" alt="image" src="https://github.com/user-attachments/assets/58facaa4-ea3d-4917-88e2-2554de76478b" />

To create a profile.

code:
```
create profile sales limit
SESSIONS_PER_USER 1
IDLE_TIME 3000
FAILED_LOGIN_ATTEMPTS 2
PASSWORD_LIFE_TIME 90;
```

<img width="351" height="191" alt="image" src="https://github.com/user-attachments/assets/738c7df6-578c-4732-a56b-16a4b172690e" />

## How to create a database clone?

Ans: It is too long of a process so read it in this wiki page.

[[CLICK HERE.| https://github.com/Uchiha3000/LINUX_docx/wiki/37.-Architecture-Part-21%E2%80%90-Backup-Part-5%E2%80%90-Database-Clone(1)#database-clone]]

# Interview day 11

## Is it necessary to take a full backup during the patching activity day?

**Ans:** It is not necessary, in industry, we take an incremental backup each day of the week except one day, on which we will take a full database backup. So, if this system is maintained, we don't necessarily need to perform a full database backup before the patching activity, because our production databases are so large that it will take a considerable amount of time to perform a full database backup of those. Plus patching activity itself needs a considerable amount of time. So if we perform both of them, it will take a large amount of time and we may not be able to finish the patching activity in the time we are allotted. We only need to perform the full database backup in case our backup system has not been maintained. 
 
## What are the types of patching?

**Ans:** Psu and LRA patch. 

## Explain the type of index?

**Ans:** There are two types of indexes: Bitmap and B-tree.

## What is the difference with example?

**Ans:**

|B-tree|Bitmap|
|------|------|
|It is used for high cardinality. Which means it is used for unique values.|It is used for low cardinality. Which means it is used for duplicate values.
|For exmaple- Mobile number, gmail, empid, addhaar number.| For example-Gender, Name, Location.|

## How to create btree and bitmap index?

Btree index code:
```
create index ind_t1_id on t1(id);
```

Bitmap index code:
```
create bitmap index ind_t1_name on t1(name);
```

## What is autobackup?

**Ans:** Auto backup in Oracle RMAN is a feature that automatically backs up the control file and, when configured, the SPFILE whenever RMAN performs a backup operation or certain database structural changes occur.

## Why do we use auto backup Or why is autobackup necessary?

**Ans:** 

1. Control file protection: It provides a backup of the control file, which stores important database information, including datafile names, redo log information, and checkpoint details.

1. SPFILE protection: It can back up the SPFILE, which stores the database initialization parameters.

1. Disaster recovery: If the control file or SPFILE is lost, the autobackup can help restore the database configuration and recover the database.

1. Simplifies recovery: RMAN can be configured to locate and restore an autobackup even when the database is mounted or the control file is unavailable.

## Where are flash back logs stored? 

**Ans:** It is stored in FRA location **"/u01/app/oracle/fast_recovery_area"**. We use this command to find the FRA location.

code:
```
SHOW PARAMETER db_recovery_file_dest;
```

<img width="733" height="151" alt="image" src="https://github.com/user-attachments/assets/0f3a1ef5-8f38-4997-b46c-82389ac5f2e8" />

## Where are listener logs stored?

It is stored here **"/u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml"**. To check the listerner log storage location we use this command.

code:
```
lsnrctl status
```

<img width="860" height="401" alt="image" src="https://github.com/user-attachments/assets/519ed6c2-c33e-4cca-af4b-5b8801fcaa0e" />


## What are the different modes of flashback and explain them?

**Ans:** There are three types of flashback:-

1. **Transactional level Flashback-**In this flashback we restore a deleted table using timestamp of the table from before it was deleted.

code:
```
select * from emp as of timestamp to_timestamp('23-JUL-26 12.07.52','DD-MON-YY HH24:MI:SS');
```

code:
```
create table emp_v as select * from emp as of timestamp to_timestamp('23-JUL-26 12.07.52','DD-MON-YY HH24:MI:SS');
```

1. **Database level Flashback-** In this flashback we restore or take the database to a previous state using a restore point we created before hand. Thing to remember is that for this flashback to work we need the Database in mount state. And after flashback we open the database using reset logs

code:
```
create restore point Thur07_26;
```

code:
```
shu immediate
```

code:
```
startup
```

code:
```
flashback database to restore point THUR07_26;
``` 

code:
```
alter database open resetlogs;
```

1. **Table level Flashback-** In this level we restore a table which was deleted from recycle bin.

code:
```
show recyclebin;
```

Then we check the deleted table's Recycle Bin name and now we do table level flashback.

code:
```
flashback table "BIN$VzSwETv5FeLgYwEAAH+00Q==$0" to before drop;
```


## Difference between Restore point and guaranteed restore point?

Ans: “A restore point is just a named SCN that can age out; a guaranteed restore point makes Oracle keep all the flashback logs needed to return to that SCN, so it never expires on its own, but you must drop it manually or it can consume the whole FRA.”

Short answer: A normal restore point is just a named alias for an SCN or timestamp, and it can age out. A guaranteed restore point (GRP) forces Oracle to retain whatever is needed to flash the database back to that point, and it never ages out until you drop it.

**Normal restore point**

* A label (name) for an SCN/time, stored in the control file.
* Makes FLASHBACK DATABASE TO RESTORE POINT before_upgrade; easier than remembering an SCN.
* Does not guarantee that flashback logs exist. Flashback logs are retained only per DB_FLASHBACK_RETENTION_TARGET and can be deleted if space is needed, so the restore point may become unusable.
* Is automatically aged out of the control file after enough time (retention governed by CONTROL_FILE_RECORD_KEEP_TIME, as it’s kept like other control file records).
* Does not require Flashback Database to be enabled just to create it (though you need it enabled to actually flash back to it).

**Guaranteed restore point**

* Same idea, but Oracle guarantees the database can be flashed back to that point.
* Oracle retains all flashback logs needed from that point forward, regardless of retention target or space pressure.
* Never ages out. It stays until you explicitly run DROP RESTORE POINT.
* Does not require Flashback Database to be enabled (Oracle still generates the flashback logs it needs). It does require archivelog mode (unless it’s the first GRP being created in a mounted state with Flashback off, in which case there are specific rules), and a Fast Recovery Area (FRA) configured.
* Can fill the FRA if left too long, since logs are never reclaimed. This can cause the database to hang when the FRA is full.

## What will happen if in expdp you don’t mention the directory name and where will it be stored?

If we don't mention the directory name it will then store the dump file and log file in a default directory for expdp named "dpdump".

<img width="1106" height="197" alt="image" src="https://github.com/user-attachments/assets/80bcfa6e-715d-4f06-a735-1aaa33e24d47" />

<img width="1025" height="165" alt="image" src="https://github.com/user-attachments/assets/b2d2ce87-285e-4f22-b731-c25a70815627" />

## What will happen if in expdp you don’t mention the dump file and log file name?

Ans: It will genereate a default dumpfile and log file name.

See in here we were taking the tom schema backup and didn't mention the dump and control file name so it genearated those name on it's own.

<img width="1042" height="621" alt="image" src="https://github.com/user-attachments/assets/15e91528-560e-4c15-b9f7-27558038cc64" />
 
## What will happen if in expdp you don’t give read and write permission to the directory?

Ans: It will then give an error.

<img width="1044" height="292" alt="image" src="https://github.com/user-attachments/assets/5bf2107c-c40d-404f-8027-b4707c983373" />


## How to perform switch over activity?

Ans: 

## Which background process helps in the generation of AWR report?

**Ans:** MMON background process is responsible for generating AWR report.

## Why can't we restore or recover the temp tablespace from Backup?

**Ans:** Because RMAN doesn't take backups of temp tablespace.

## How to check how many temp files are there?

**Ans:** We use the view **dba_temp_files** for that.

```
select FILE_NAME, TABLESPACE_NAME from dba_temp_files;
```

<img width="655" height="130" alt="image" src="https://github.com/user-attachments/assets/7810e911-273f-4744-b4cb-357097dfa6de" />

## How to check the default temp tablespace?

**Ans:** We use the view named **database_properties** for this

<img width="1220" height="127" alt="image" src="https://github.com/user-attachments/assets/8d64c94e-8ddb-4297-9f60-c80caf0a0541" />

## Difference between clean or free block and dirty block?

## When is a free block called dirty block is it before or after commit?

Ans: When changes are made in the data inside the clean block and after a commit statement is run then it turns into a dirty block. When  data is added inside the free block and after a commit statement is run then it turns into a dirty block.


## What is quota?

**Ans:** A quota is the amount of space a user is allowed to use in a specific tablespace.

## How to check a users quota?

code:
```
select username, max_bytes/1024/1024 "Size in MB"  from dba_ts_quotas where username like 'AKASH';
```

<img width="965" height="120" alt="image" src="https://github.com/user-attachments/assets/1f2d822b-faef-456d-b0c2-c09a45133128" />

## How to resize quota?

code: 
```
create user Akash identified by oracle quota 10 M on users;
```

Resizing code:
```
alter user Akash identified by oracle quota 50 M on users;
```

## How to increase a tablespace size?

**Ans:** There are two ways to increase a tablespace size:-

1. Resizing the datafile

```
alter database datafile '/u01/app/oracle/oradata/sha/akash01.dbf' resize 122M;
```

1. Adding a datafile

```
alter tablespace AKASH add datafile '/u01/app/oracle/oradata/sha/akash02.dbf' size 10M;
```

## When should a datafile be added in a tablespace and when should the datafile be resized?

**Ans:** First, we will check if the datafile is completely 32 GB full, if it is full then we will add another datafile, if not then we can resize the datafile.

## How many types of SQL query are there?

**Ans:** DDL, DML, DQL, DCL, TCL

## How to check dead lock session?

**ANS:** We will use the view v$session.

code:
```
select SID, SERIAL#, USERNAME, BLOCKING_SESSION from v$session where BLOCKING_SESSION is not null;
```

## How to offline a tablespace?

code:
```
alter tablespace icwr offline;
```

## Which tablespace can we offline?

**Ans:** We can turn off users tablespace. Technically we can also turn off sysaux tablespace but we are not allowed to do that as a DBA working in production environment.

## How to check archive log is on or not with view?

code:
```
select log_mode from v$database;
```

## How many types of auditing are there?

There are three types of auditing:-

1. Fine grained Auditing
1. Value based Auditing
1. Standard Auditing

## What is view?

**Ans:** A view is a virtual table that stores our output, which logically depends on our requirements.

## What is synonym?

**Ans:** Synonym is an alias name which help us to hide the owner name and object name of a schema object.

## Explain the synonym types?

**Ans:** There are two types of synonyms:-  

* Public Synonym 
* Private Synonym

A public synonym has no owner it belongs to the public, while a private synonym has an owner, which is its creator. Any user with permission can use a public synonym, while to use a private synonym except for its creator, other users need to have privilege to use that synonym, and they have to mention the private synonym owner name. 

## What is index? How to check if an index is being used or not?

**Ans:** An index is an optional object that stores column values with their ROWID. An Index basically helps improve query performance, making it faster. Instead of scanning the full table, system scans the particular indexes that is why the query retrieval gets faster.

We can check if a index is being used or not using, auto trace. To know more go to the wiki - https://github.com/Uchiha3000/LINUX_docx/wiki/INDEXES#how-to-create-a-index-or-btree-index

## How to check in which column is a index being created?

code:
```
select INDEX_OWNER,INDEX_NAME,TABLE_OWNER,TABLE_NAME,COLUMN_NAME from dba_ind_columns where TABLE_NAME='T1';
```

# Backup Day 12

## What is backup?

**Ans:** A backup is a copy of database files or database objects that is stored separately and used to restore and recover the database in case of data loss, corruption, or system failure. It helps protect data and maintain business continuity.

## Explain Backup types? 

**Ans:** There are two types of backup- Physical backup and Logical Backup. Now Physical Backup is divided into two types- Cold Backup and Hot Backup.

Cold Backup- When our database is in shutdown mode, and we take backup by copying our files from one location to other. In industry we rarely take cold backup because it is very time consuming and we don't shutdown the database very often. For example taking a cold backup of a 10tb database is going take 12-14 hrs by copying and pasting all the files.

Hot Backup- It is taking our backup when our database is running. This hot backup is done via a use of a tool called RMAN. Full form of RMAN is Recovery Manager.

## Difference between Hot and Cold Backup?

Cold Backup- When our database is in shutdown mode, and we take backup by copying our files from one location to other. In industry we rarely take cold backup because it is very time consuming and we don't shutdown the database very often. For example taking a cold backup of a 10tb database is going take 12-14 hrs by copying and pasting all the files. It only involves restore.

Hot Backup- It is taking our backup when our database is running. This hot backup is done via a use of a tool called RMAN. Full form of RMAN is Recovery Manager. It involves both restore and recover.

## Give an example of cold backup?

**Ans:** A cold backup involves shutting down the database cleanly and copying all physical database files to a secure backup directory.

## What is RMAN?

**Ans:** RMAN or Recovery Manager is a utility tool used to take Hot backup. It also allows us to perform restore and recovery.

## What is RMAN Retention Policy?

**Ans:** RMAN Retention Policy is a rule that determines how many backups or how much backup history should be retained for database recovery. It helps RMAN identify backups that are no longer required and can be deleted.

There are two types of retention policies:-

1. Redundancy-based retention policy: Specifies how many backups of each datafile RMAN should retain.

code:
```
CONFIGURE RETENTION POLICY TO REDUNDANCY 2;
```

<img width="625" height="125" alt="image" src="https://github.com/user-attachments/assets/f8947ce6-4043-4016-a006-e2804afd9da4" />

1. Recovery Window-based retention policy: Specifies the number of days for which the database should remain recoverable.

code:
```
CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 7 DAYS;
```

<img width="627" height="146" alt="image" src="https://github.com/user-attachments/assets/0c13b939-8b7c-4dae-90b5-f741dfce3533" />

## How to check RMAN retention policy?

code:
```
show all
```

<img width="1051" height="392" alt="image" src="https://github.com/user-attachments/assets/f055b535-16ec-4da3-9042-6b91e9ab53b4" />

## Difference between obsolete and expired backup?

**Ans:** 

**Obsolete Backup:** These are backups that are no longer required according to the RMAN retention policy. Which means new backups have taken their place and these obsolete backups are not needed to perform recovery.

**Expired Backup:** These are backups whose records exists in RMAN repository but there are no physical file of these backup.

## How to check obsolete backup?

code:
```
report obsolete;
```

To delete obsolete backup we use this.

```
delete obsolete;
```

## How to check expired backups?

code:
```
crosscheck backup;
```

code:
```
list expired backup;
```

## What is the difference between restore and recover?

**Ans:** To understand restore and recovery, lets take an example. Suppose we have taken a backup of our database at 7 pm. Now at 7:30 pm our database encountered some problem and crashed. So when we bring back our physical database files from that backup, that is known as restore of our database as it restores our database files to how they were at 7 pm when the backup was taken. Now from 7 to 7:30 pm a lot of transactions took place in the database. To recover those transactions, Oracle reads redo from the archive logs (and online redo logs if needed) and applies changes to the restored datafiles so that all committed changes are brought forward and any uncommitted transactions get rolled back using undo, bringing the database to a consistent target recovery state or current state.

## What are the types of recovery you are aware of?

**Ans:** There are two main types of recovery: complete recovery and incomplete recovery (along with terms like instance/crash recovery and media recovery when talking about how or why recovery happens).

Complete recovery: Suppose our database crashed at 8:00 pm, using complete recovery we apply all available redo up to the point of failure so we do not lose committed data before the crash. Once recovery is done and whatever caused the issue is fixed, we open the database normally (ALTER DATABASE OPEN;), so our database is up and running with all available committed changes, not stuck in a crashed state.

Incomplete recovery: Suppose our database crashed at 8:00 pm (or a bad mistake like a dropped table happened at 7:45 pm), then at 7:30 pm our database state was still good and running. So using an SCN number, date/time, or log sequence, we can recover our database to that earlier point in time, and then open it with ALTER DATABASE OPEN RESETLOGS; because we stopped before the latest redo.

## How to clone a database?
Suppose there are two servers S1 and S2. In S1 there is prod database which you want to clone in S2.

Step 1: Take a full database backup of the database in S1.

Step 2: In S2 we add a new sid.

code:
```
vi /etc/oratab
```

Step 3: Next, we need the same password for both server's database. So we create password files with same password on both server.

code:
```
orapwd file=/u01/app/oracle/product/19.0.0/dbhome_1/dbs/orapwprod password=Welcome#321 entries=10 force=y
```

Step 4:  Now we make network configuration on S1. We need to make listener and tns files (i.e. service files). Then send the tns file to S2. Make sure you check the network configuration.

Step 5: In S2 we create a pfile for the clone database we are creating. Since the cloned database name is ram, the pfile name will be initram.ora.

code:
```
vi initram.ora
```

code:
```
*.db_name='prod'
```

Step 6: Now that our pfile for ram database has been created we will open the ram database in nomount state.

Step 7: Next we will open the pfile of prod database which is in S1 and from this pfile, we will create control file locations and audit file location.

Step 8: Then we will enter RMAN of prod database which is in S1, using auxiliary in S2.

code:
```
rman target sys/Welcome#321@prod auxiliary sys/Welcome#321
```

Step 9: Next we will run this script file.

code:
```
run
 {
 duplicate database to ram from active database
 spfile
 parameter_value_convert=('prod','ram')
 set db_file_name_convert='/u01/app/oracle/oradata/PROD/','/u01/app/oracle/oradata/RAM/' 
 set log_file_name_convert='/u01/app/oracle/oradata/PROD/','/u01/app/oracle/oradata/RAM/'
 set control_files='/u01/app/oracle/oradata/RAM/control01.ctl','/u01/app/oracle/fast_recovery_area/RAM/control02.ctl'
 set db_name='ram'
 nofilenamecheck;
 }
```

## How to restore a datafile using backup?

**Ans:** To restore a normal datafile using backup we have to do the following:-

Step 1: We offline the datafile or tablespace.

Step 2: Assuming we already have a full database backup or backup of that particular data file. We next find out the datafile number from dba_data_files view.

code:
```
select file_id, file_name from dba_data_files;
```

Step 3: Next we enter RMAN and restore and recover that particular missing datafile.

code:
```
restore datafile 5;
recover datafile 5;
```

Step 4: Next we take the tablespace online.

code:
```
alter tablespace Akash online;
```

## How to restore a system datafile using backup?

Ans: If our system datafile is missing, then our database cannot remain open as system datafile contains core data dictonary.

Step 1: Shut down the database using abort mode, then open it in mount mode.

code: `shu abort`

code: `startup mount`

Step 2: Now we enter RMAN prompt and we can either restore and recover the system tablespace or the datafile.

code: 
```
restore datafile 1;

recover datafile 1;
```

_**OR**_

code:
```
restore tablespace system;

recover tablespace system;
```

Step 3: Now we open the database.

code: `alter database open;`

## How to restore a sysaux datafile using backup?

Step 1: Shut down the database using abort mode, then open it in mount mode.

code: `shu abort`

code: `startup mount`

Step 2: Now we enter RMAN prompt and we can either restore and recover the sysaux tablespace or the datafile.

code: 
```
restore datafile 3;

recover datafile 3;
```

_**OR**_

code:
```
restore tablespace sysaux;

recover tablespace sysaux;
```

Step 3: Now we open the database.

code: `alter database open;`


## How to restore a undo datafile using backup?

Step 1: Shut down the database using abort mode, then open it in mount mode.

code: `shu abort`

code: `startup mount`

Step 2: Now we enter RMAN prompt and we can either restore and recover the undo tablespace or the datafile.

code: 
```
restore datafile 4;

recover datafile 4;
```

_**OR**_

code:
```
restore tablespace undotbs1;

recover tablespace undotbs1;
```

Step 3: Now we open the database.

code: `alter database open;`

## How to restore a temp datafile using backup?

**Ans:** You do not restore a TEMP datafile from backup. Temporary tablespaces hold transient sort/hash data and do not generate redo, so RMAN does not back them up or restore them.

When a database is restored or opened, Oracle automatically recreates missing tempfiles if the path is valid, or you can add a new tempfile to the temporary tablespace:

code: `ALTER TABLESPACE temp ADD TEMPFILE '/u01/app/oracle/oradata/prod/temp02.dbf' SIZE 500M;`

## How to restore a users datafile using backup?

**Ans:** Since users is a standard tablespace we can restore it while our database is open.

Step 1: Take the users tablespace in offline mode.

code: `alter tablespace users offline;`

Step 2: Now we enter RMAN prompt and we can either restore and recover the undo tablespace or the datafile.

code: 
```
restore datafile 7;

recover datafile 7;
```

_**OR**_

code:
```
restore tablespace users;

recover tablespace users;
```

Step 3: Now we take the tablespace online again.

code: `alter tablespace users online;`

## How to recover a missing control file if our database is running?

**Ans:** We cant't recover control file if our database is in open mode. We need to take it to no mount mode, since in this mode, parameter file like spfile or pfile is read. Also it is before mount state where control file are read.

Step 1: Shut down the database using abort.

code:
```
shu abort
```

Step 2: Then take the database to nomount mode and enter RMAN.

Step 3: Now we restore control file from auto backup.

code:
```
restore control file from 'autobackup location' 
```

Step 4: Now we take the database to mount state. Followed by recover database, and finally we open the database with reset logs.

```
ALTER DATABASE MOUNT;
RECOVER DATABASE;
ALTER DATABASE OPEN RESETLOGS;
```

## What is the purpose of SQL file in impdp?

**Ans:** The purpose of of SQL file in impdp is to convert dumpfile contents to SQL file.

## What is the use or purpose of remap schema?

**Ans:** It copies and paste a users objects from one schema to another. It helps in renaming a schema. It helps in creating entirely new schema. It helps in merging schema.
 
## How to take a row backup using expdp?

**Ans:** 

```
expdp system/password DIRECTORY=dpump_dir DUMPFILE=emp_rows.dmp TABLES=hr.employees QUERY=hr.employees:"WHERE department_id = 50 AND salary > 5000"
```

## What is the use of table exist action? How many of them are there? What are their uses?

**Ans:** TABLE_EXISTS_ACTION is an impdp parameter that tells Data Pump what to do when a table it is trying to import already exists in the target schema.

* SKIP (Default): Skips creating and loading the existing table and moves on to the next object. Safe default when you don't want to touch existing tables.

* APPEND: Keeps existing rows and appends new rows from the dump file. Useful for loading incremental rows (watch out for primary key/unique constraint violations or duplicate data).

* TRUNCATE: Truncates (deletes all rows from) the existing table and then loads rows from the dump file. Keeps the existing table structure, grants, and indexes/constraints intact.

* REPLACE: Drops the existing table and recreates it from the dump file before loading data. Useful when table structure changed, though it can affect dependent objects/grants/constraints if not careful.

## What is data guard? 

**Ans:** Oracle Disaster Recovery or High Availability Solution that maintains a synchronized copy of the primary database. Basically, we have one or more copies of the primary server. The transaction done in the primary server will be transferred to the standby server. This happens because the transactions are stores in Redo logs, and we transfer these logs to standby and apply them. So the standby database is an exact copy of the primary or main database. The standby database is maintained in a different location. The synchronization of primary and standby server should be instantaneous.

## What is the purpose of data guard?

**Ans:** 

**Disaster Recovery & Business Continuity:** If the primary database or site goes down due to hardware failure, corruption, or an outage, a standby database can take over via switchover (planned) or failover (unplanned).

**Data Protection:** Prevents or minimizes data loss depending on the configured protection mode (Maximum Protection, Maximum Availability, or Maximum Performance).

**Workload Offloading:** Allows read-only queries, reporting, backups, or testing on standby databases without burdening the primary database.

## What is the types of data guard you are aware of?

**Ans:** 

Physical Standby: It means block by block will be copied from the primary database to the standby database. Which means same structure, same datafile, same table, etc, everything will be the same. It is mainly used in disaster recovery and high availability. Redo is applied directly to data blocks using the Managed Recovery Process (MRP).

Logical Standby: It is a standby database that receives redo information from the primary database, but instead of copying the exact data blocks, Oracle converts the redo into SQL statements (such as INSERT, UPDATE, and DELETE) and executes them on the standby database.

Snapshot Standby: It is used for development, application validation, or testing. This is a physical standby database that should be temporarily opened in read and write mode. In this standby, Redo log data continues to be received but is not applied until the database is converted back to a physical standby.

## What is active Data guard?

**Ans:** Active Data Guard (ADG) is a feature that allows a physical standby database to be open READ ONLY while simultaneously applying redo (READ ONLY WITH APPLY) from the primary database.

## What are the redo transport services you are aware of?

**Ans:** They are LGWR and ARCn.

## What is the purpose of LNS, RFS & MRP process?

**Ans:**

LNS: It runs on primary and reads online redo logs and sends them to standby destination.

RFS: It runs on standby and receives incoming redo data from primary and writes them on standby redo logs or archived redo logs.

MRP: It runs on standby and it reads the standby redo logs or achived logs and applies changes on the standby data files.

## How many standby can we configure for a single primary?

**Ans:** Up to 30 standby databases, can be configured for a single primary. Although in industry we see 2 to 3 standby databases.

## If we have multiple standby for a single primary and if disasters occurs how do we decide which standby can be used or will be used as the next primary?

**Ans:** We use DGMGRL (Data Guard Broker) to set up the standby for failover. We simply run this command.

```
FAILOVER TO <standby_db_unique_name>;
```