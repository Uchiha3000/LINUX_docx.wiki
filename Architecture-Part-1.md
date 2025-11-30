# Architecture Part 1

## How to change the color of text or color of terminal in SQL?
Ans: 

Step 1: Right click on the terminal and go to preferences.

<img width="1157" height="811" alt="image" src="https://github.com/user-attachments/assets/8ef6721b-fbbe-4783-aa9c-ee138cc79dde" />

Step 2: A popup menu will appear. Here you can change your font size, text color, background color etc.

<img width="1035" height="787" alt="image" src="https://github.com/user-attachments/assets/98b498a9-2e99-42c8-8371-e895b593a91a" />
 
## How to log into SQL prompt?
Ans: Type ". oraenv" then database name, which in our case is "prod", then we login as system user "sqlplus sys/oracle as sysdba". Finally we are in SQL prompt.
  
<img width="1650" height="557" alt="image" src="https://github.com/user-attachments/assets/de470338-cef6-42a2-b23b-6b72cd4238de" />

## What does "Connected to idle instance" mean? How to start a database?
<img width="1351" height="186" alt="image" src="https://github.com/user-attachments/assets/8d1629a0-58ae-4e55-b829-cbfbf7e2a537" />


Ans: It means my database is on shutdown state. To start up the database type "startup". It also means that the database can be shutdown and startup only by sys user. Once database is opened this message will show. 

<img width="998" height="412" alt="image" src="https://github.com/user-attachments/assets/6662cde2-50ff-45c2-9d32-3cbd4dd904ac" />

After opening the database we can close the terminal and relogin as hr user by typing "sqlplus hr/oracle".

<img width="1901" height="656" alt="image" src="https://github.com/user-attachments/assets/1bb630c3-f4ac-4f93-8528-3660dfbaf797" />

 
## After opening the database if we close the terminal will the database still run or shut down?
Ans: It will still run. 

## How to change the users without closing the terminal?
code: conn sys/oracle as sysdba. 

<img width="593" height="242" alt="image" src="https://github.com/user-attachments/assets/f0fb8b4f-04da-47f0-aea3-20af18f0fc38" />

## After LINUX installation our sample schema the hr user is in a locaked state. How to unlock it.
code: alter user hr identified by oracle account unlock;

<img width="1129" height="146" alt="image" src="https://github.com/user-attachments/assets/c53ae74a-a0bd-45d0-b792-27f745702549" />

## How to shutdown database.
Ans: Login as sys user again "" and type "".


