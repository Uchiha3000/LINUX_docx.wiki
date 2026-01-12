# Architecture Part 15

## What is alert log?
Ans: When we work on database we get errors or warnings, those warnings are recorded into a file called alert log

## Types of Shutdown:-

<img width="1533" height="585" alt="image" src="https://github.com/user-attachments/assets/5169e139-c98d-40d4-8b9f-e3c1fd9e1a9d" />

Shutdown immediate- We have been using it till now. code: shu immediate

Shutdown Abort- **DO NOT USE THIS COMMAND, AS DBA PROFESSIONAL BECAUSE YOU WILL BE KICKED OUT.** 

* Allow new connection: After we have fired the shutdown command it won't allow a new connection. Shutdown mode: abort, immediate, transactional and normal. For example, we are working in a company, and sysdba already fired the shutdown command, I a noraml user if I try to connect to DB, I won't be able to.

* Wait until session ends: Taking the previous example if a sysdba fires, shutdown abort or immediate or transactional it will not wait for users to log out. It will shoutdown the database, but if sysdba fires shutdown normal then it waits for the users to log out.