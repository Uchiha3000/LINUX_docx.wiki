# Architecture Part 15

## What is alert log?
Ans: When we work on database we get errors or warnings, those warnings are recorded into a file called alert log

## Types of Shutdown:-

<img width="1533" height="585" alt="image" src="https://github.com/user-attachments/assets/5169e139-c98d-40d4-8b9f-e3c1fd9e1a9d" />

Shutdown immediate- We have been using it till now. code: shu immediate

Shutdown Abort- **DO NOT USE THIS COMMAND, AS DBA PROFESSIONAL BECAUSE YOU WILL BE KICKED OUT.** 

* Allow new connection: After we have fired the shutdown command it won't allow a new connection. Shutdown mode: abort, immediate, transactional and normal. For example, we are working in a company, and sysdba already fired the shutdown command, I a noraml user if I try to connect to DB, I won't be able to.

* Wait until session ends: Taking the previous example if a sysdba fires, shutdown abort or immediate or transactional it will not wait for users to log out. It will shoutdown the database, but if sysdba fires shutdown normal then it waits for the users to log out.

* Wait until current transaction ends: For example if a user is in the middle of transaction, and the dba fires a shutdown, so abort and immediate shutdown won't wait for the currents transactions to end it will forcefully shutdown, but shutdown transactional and normal will wait.

* Force checkpoint and close file: It will go through the log file, collect all the new SCN number, logsys number, archive log number, sequence number and write it in the control file and update data files header. It will write all the dirty blocks from DB buffer cache to data file. Shutdown abort will not wait for full checkpoint, whereas shutdown immediate, transactional and normal will wait.

## When does a transaction end?
Ans: It ends when we commit or roll back. A transaction is DDL and DML statements.

## When does a DML transaction end?
Ans:  It ends when we commit or roll back.

## What is full checkpoint?
Ans: It will go through the log file, collect all the new SCN number, log sys number, archive log number, sequence number and write it in the control file and update data files header. It will write all the dirty blocks from DB buffer cache to data file. 