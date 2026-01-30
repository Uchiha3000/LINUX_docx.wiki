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

## Testing normal shutdown.

Step 1: Open two tabs in one you login as sys user and in the other as normal Hr user.

<img width="964" height="723" alt="image" src="https://github.com/user-attachments/assets/73466dad-2272-46a7-912f-b5e95ee33fd1" />

<img width="964" height="650" alt="image" src="https://github.com/user-attachments/assets/16a19487-33c2-4560-bfd9-d728473639b4" />

Step 2: You try to shut down the DB from sys user while the Hr is still connected to the database.

<img width="959" height="655" alt="image" src="https://github.com/user-attachments/assets/77d975e3-4b66-412e-aedd-e9ba9bfbe7c3" />

Step 3: You log out from Hr user and then you see that the database is also shutting down from sys user terminal.

<img width="964" height="597" alt="image" src="https://github.com/user-attachments/assets/9c15f693-114f-4de2-813c-746995d8148a" />

<img width="962" height="740" alt="image" src="https://github.com/user-attachments/assets/9dc01f81-bf75-49cf-bd04-667fbfff385a" />

## Testing shutdown transactional

Step 1: Open the database from sys user and login to hr user again.

<img width="684" height="180" alt="image" src="https://github.com/user-attachments/assets/3c0d2754-3fc2-404c-9ab8-5a4ffb20460f" />

<img width="678" height="288" alt="image" src="https://github.com/user-attachments/assets/2c9691fe-6cda-4a86-9330-aa2096385695" />

Step 2: Now in hr user try a DML query.

code: update employees set salary=25000 where employee_id=101;

<img width="606" height="132" alt="image" src="https://github.com/user-attachments/assets/2d1de34d-f98d-45ea-8569-e1cdc03b701a" />

Now since we didn't commit or rollback in this Hr user tab so our transaction is still processing.

Step 3: Try the transactional shutdown in sys user.

code: shu transactional

<img width="732" height="96" alt="image" src="https://github.com/user-attachments/assets/3fefb79c-5dae-41f2-8a7b-7ce12bd49b34" />

Step 4: Commit in the Hr user tab to complete transaction and try shu transactional again.

<img width="498" height="83" alt="image" src="https://github.com/user-attachments/assets/e4f7285a-f075-4eab-b7d9-68dd1afd366a" />

<img width="302" height="104" alt="image" src="https://github.com/user-attachments/assets/1a25f216-3b43-4bfd-b25d-fcc6fe70f368" />

## What is the alert log location and how to open it and what does it do?
code: cd /u01/app/oracle/diag/rdbms/prod/prod/trace/

code: tail -15f alert_prod.log

<img width="725" height="58" alt="image" src="https://github.com/user-attachments/assets/d3a77d62-9e3e-46b9-8c44-1334d6365bb8" />

<img width="685" height="315" alt="image" src="https://github.com/user-attachments/assets/276a8a39-e089-4bfd-b627-79864fa48d05" />

Now startup the database in sys user terminal, and check how all the process that are being startup are written in alert log.

<img width="682" height="494" alt="image" src="https://github.com/user-attachments/assets/933a3be6-8188-4e51-98d5-ad4e5a4b5443" />

<img width="797" height="513" alt="image" src="https://github.com/user-attachments/assets/8baa0d46-1b69-4269-a038-86968b84a6d6" />

Now shutdown the database in sys user terminal, and check how all the process that are being shutdown are written in alert log.

<img width="339" height="31" alt="image" src="https://github.com/user-attachments/assets/857f48e7-8903-4649-ad3e-6202d6ea642c" />

<img width="599" height="258" alt="image" src="https://github.com/user-attachments/assets/4472c3f2-d032-4d42-a186-a760e493f3bc" />

[Note: whenever there were major issues in database, then when connect to oracle, then oracle used to ask for alert log file and trace file.]

## What is the main purpose of alert log file?
Ans: Every error starts with ora_number. Every 2 minutes this alert log file is monitered through crontab, whenever there any error occurs and a number is found immedaitely a mail is send to all the dba's.  Now the dba can check and solve the error. For example a dba is off duty and a error occurs. Now the person who is now in duty has to solve the error, if he can't solve it then you have to come and solve it. If he solves it then another mail will go to you informing that the error has been solved. So a mail is configured in this error handling system.

Whatever we do in a DB is stored in a alert log file.

## How to find out all the process that are involved in Database.
Step 1: Make sure your database is started up. 

Step 2: In dollar prompt type the code given below.

code: ps -ef | grep prod

<img width="1199" height="593" alt="image" src="https://github.com/user-attachments/assets/db873451-dcef-45f0-afa4-8d2ecd8a9ef8" />

<img width="810" height="415" alt="image" src="https://github.com/user-attachments/assets/f35dc276-202d-4aff-898e-011ddb052ee5" />

Shut down  the database and run again ps -ef | grep prod

<img width="1016" height="88" alt="image" src="https://github.com/user-attachments/assets/bcaa956f-c6d9-4934-9c9c-5b968566a76a" />
