# Architecture Part 1- DQL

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
Ans: Login as sys user again "alter user hr identified by oracle account unlock;" and type "shutdown immediate".

<img width="1145" height="431" alt="Screenshot 2025-12-01 101756" src="https://github.com/user-attachments/assets/f64565fa-238f-49dd-927f-6b6c4d4a5e8d" />

If the shutdown is correct then this will show up.

<img width="575" height="250" alt="image" src="https://github.com/user-attachments/assets/f779dcb4-4c19-4a3e-8b1a-4d0550890f89" />

## Understanding Architecture diagram of Oracle Database.

<img width="1762" height="729" alt="image" src="https://github.com/user-attachments/assets/fa386b53-6c22-4c6c-bef3-bedaa1fa907d" />

Ans:  The database is divided into 3 parts- **Logical Area, Background Area** and **Physical Area**. 
1. **Logical Area:** RAM is the logical area. When we start a DB the first things that comes or gets created is the Logical Area. Logical Area is also called Shared Global Area (SGA). This SGA is divided into a few components Share Pool, DB Buffer Cache, Java Pool, Stream Pool, Large Pool and Redo Buffer Cache. Now Share Pool is also divided into three components Library Cache, Data Dictionary & Optimizer.

2. **Vertical Container or Background Process: ** 

  * SMON-System Monitor
  * PMON- Process Monitor
  * DBWn- Database Writer
  * CKPT- Checkpoint 
  * LGWR- Log writer
  * AREC- Archive Process

3. **Vertical Container or Physical Area:** This section is made up of three files Data Files, Control Files and RedoLog Files.

## Q. What is Instance?
**Ans:** It is the combination of Background Process and Logical Area. Any user is connected to the Instance but they cannot connect to the physical location or Vertical Container. 

## How a DQL query is processed in DB internally?
**Ans:** When a user types the query it reaches the server through User Process. This user process is generated the moment the user connects to the instance. Every users has their own user process. The moment the user connects to the Instance two process are generated  user process & server process. Make note that this user and server process is crated when he connects to the instance and will remain connected until the user is logged out. 

There are two types of server process- shared server process and dedicated server process. Dedicated Server process is when for every individual a server process is created. Shared Server Process is when all users share one server process which delays the process.

The users query is carried to the Instance by the user process after that server process pickups the query and parses it and generates a hash code. This Hash code is generated for every query like DDL, DML, DQL, etc. Now in the Library Cache has a small area called SQL area where all queries and hash code are stored. Now in the Library Cache it checks if the query is written correctly or not (basically the syntax of the query), which is called syntax check. If the query is incorrect then server process return syntax error to the user. When correct query comes to Library Cache it passes the query to Data Dictionary.  

[Note: Parsing is breaking it down to pieces.] 

Now Data Dictionary has all the meta data of all the file and objects of the database. Now  Data Dictionary has semantic check. Which means checking if the table name is correct or not, column name is available in the table or not, user has permission to see the value or not, etc. If not then error message will be given to the user giving a * under the problematic area in the query.

[Meta Data is data of data. For example the tables, objects, views  each locations are stored in meta data. It even has how many rows the table has which user has access to it.]

After Data Dictionary  the server process bring the query to the Optimizer. Its main job is to create multiple execution plans.  It creates multiple plans because it will then check  the most optimum plan based on time and resources. After choosing the most optimum plan the server process comes to the Data Files with that plan.

Now in Data File whatever data we are using is stored in a oracle data block. The size of this data blocks are 2kb, 4kb, 8kb and 32kb. The data block size is set when we are creating the database. Now according to the industry standard 8 kb is the data block size, which means that 8kb data block is mostly used in industry. So our Data File is filled with 8kb data block. Now when server process reaches the data file and tries to find the data block containing data of the table from the query, this time server process is guided by meta data to find the data block. Once server process finds the data block in Data File it creates a copy of the data block and sends it to DB Buffer Cache.

Finally from DB Buffer Cache the server process return the output to user process. When the copied data block is inside DB Buffer Cache it is called clean block.

## How many types of Data block are there?
Ans: There are four types of data block:

* Cleaned Block

* Dirty Block

* Pinned Block

* New Block