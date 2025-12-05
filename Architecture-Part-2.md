# Architecture Part 2- DML SQL

## Understanding Architecture diagram of Oracle Database Part 2.

<img width="1836" height="797" alt="image" src="https://github.com/user-attachments/assets/6e69c783-c442-4a4a-8b40-872a8136660d" />

DML Query- Update employees set salary=15000 where employee_id= 101;

Since we are now understanding DML query, the process will be a little different from the previous DQL query. First of all, the process of going through Library Cache, Data Dictionary, and Optimizer will remain the same.  Now when the server process is in the Data File, it will search the data block, which contains the information of that employee whose employee_id is 102. Now that the data block will be copied and sent to the DB Buffer Cache. This data block is called a **clean block**. Now according to the query the salary should be updated to 15000, the updating of the value happens by deleting the old value and adding the new value which is 15000. The moment the data is changed inside the clean block, it will be known as **dirty block**.

The query statement will be readied into  Redo log Buffer Cache. Keep in mind that the statements are not written in Redo log Buffer Cache in case of DQL query. But DDL, DMl statements are written in Redo log Buffer Cache. Right now we are taking the example of 1 user but in a banking system or an amazon system in a minute few lakhs trasnactions are stored in Redo log Buffer Cache. But remember this is a temporary storage space.

<img width="1268" height="633" alt="image" src="https://github.com/user-attachments/assets/a619c68c-c1d7-402e-9445-9f8cf4d524c2" />

<img width="1273" height="554" alt="image" src="https://github.com/user-attachments/assets/1854e72b-b1d5-4bdc-b388-7be883bc4d11" />

## Q. What is the disadvantage of Logical Area?
Ans: It is a digital space, so a temporary space. Here data can be lost if the power suddenly turns off.

## Q. What are the scenario when the statements that are in Redo log Buffer Cache are stored in RedoLog File?

Ans: 

1. Every 3 seconds automatically all statements that are written in RedoLog Buffer Cache will be written to RedoLog File. This is done by **LGWR process**, which has the job of writing all statement that are in RedoLog Buffer Cache to RedoLog File.

2. If 1/3 of RedoLog Buffer Cache is full then also the statements will be written in RedoLog File.

3. When fires commit statement. 

4. If the size of Redo Log Buffer Cache becomes 1Mb then also it will be written in Redo Log File. 

## Q. If 3 persons are writing queries using the same database at the same time, and only 1 user is committing his queries how will the system identify which queries should be committed and saved into the RedoLog File. 

Ans: Since the database started every nano second a number is generated which is called SCN (System Change Number). The moment the user fires the commit statement then all the queries of the user gets this SCN number fixed in it's prefix. This is how the system understands when the queries are executed and committed.  This SCN number tells us which query was run first.

## Q. If the default salary of employee 101 is 5000, then a user puts a query "Update employees set salary=25000 where employee_id= 101;" but doesn't commits it. Now what will be the salary shown for employee 101?

Ans: The salary 5000 will be shown because of a [process known as **read consistency**.

## Q. What is CKPT?
Ans: CKPT is check point. There are two types of Check point, incremental checkpoint and  full checkpoint. A incremental checkpoint automatically executes after every 3 seconds. It will check and collect the new SCN number which is in the prefix of the queries written in RedoLog File and writes them into the Control File, along with Log Sequence number. It also informs the DBWn to update their dirty block in Data Files.

## Q. What is Checkpoint information?
**Ans:** SCN number, Log Sequence number, etc. 

[Note: Log Sequence number is the number that is generated for the files that are stored in RedoLog Files.]
 
## Q. Explain DBWn process.

Ans: The process which is responsible for writing dirty block information to Data File is called DBWn. It is a lazy writer. It will not write automatically, it will only write when asked to write by  Full CKPT. 

<img width="1497" height="640" alt="image" src="https://github.com/user-attachments/assets/c6713f95-bfa0-47af-9bf3-2eb541a59c98" />

## Q. What files are present in Data File?
Ans: They are:-

1. System01.dbf
2. sysaux01.dbf
3. undo01.dbf
4. temp01.dbf
5. users01.dbf 

These are all binary files.

<img width="1367" height="725" alt="image" src="https://github.com/user-attachments/assets/cda25d40-e79c-4846-a512-cf95d6f3ebe3" />

## How to check on Data Files?
Ans: 

Step 1: Go to virtual machine and login into oracle and open the terminal. 

<img width="1385" height="1042" alt="image" src="https://github.com/user-attachments/assets/bdde3af8-86d0-47bf-9e6c-5050947b3cd1" />
<img width="1919" height="1199" alt="image" src="https://github.com/user-attachments/assets/dbec711a-0b99-493e-a6ba-bc4ebd790a44" />


Step 2: In the terminal make sure you are on dollar prompt. Then go to the PROD folder by 
code: cd /u01/app/oracle/oradata/PROD/

<img width="1438" height="954" alt="image" src="https://github.com/user-attachments/assets/f0820c42-3298-4045-ae7c-196f70591435" />

There are three types of file in PROD folder  **Control File** with extension **.ctl**, **Data File** with extension **.dbf** & **RedoLog File** with extension **.log**.

## Q. What are parameter files?  
Ans: There are two more files. They are parameter files, namely spfile and pfile.

The full form of spfile is system parameter file. The naming convention of spfile is this spfileprod.ora (spfile[sid].ora). Here sid means system id. This is a binary file so we can't make changes in it.

The pfile is a normal text file which we can change normally. The naming convention of pfile is initprod.ora (init[sid].ora). All the contents that are written in spfile is also writtten in pfile. The difference is we can edit a pfile while we can't edit a spfile.

There is another data file is there which is called password file. The naming convention of password file is orapwprod (orapw[sid]). This password file only contains the password of db user password. Right now we only have sysdba user so only sysdba users password is in the password file.

## Q. Where are spfile, pfile and password file located?

Ans: From the $ prompt.
code: cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
code: ls -l

<img width="727" height="422" alt="image" src="https://github.com/user-attachments/assets/9f5afc0b-2fd1-4ed6-8238-3b54f701e205" />

Here you can observe the spfile saved as with .ora extension and password file as orapwprod. The pfile is not here right now because we have to create it.

## Q. How to create pfile?
Ans:

Step 1: Login to Sql prompt as sys user.

<img width="632" height="212" alt="image" src="https://github.com/user-attachments/assets/9c67a2e7-cac2-4a3a-9713-6c87908efe4f" />


Step 2: As you can see from the picture above "Connected to idle instance" means the database is not running. So we start the database by the query "startup".

<img width="530" height="190" alt="image" src="https://github.com/user-attachments/assets/f7792a09-6150-4fa9-a881-ef7c9e58c00b" />

Step 3: Temporarily exit the SQL prompt, then again login to SQL prompt using sys user. Now we see production version information, etc.  

<img width="743" height="211" alt="image" src="https://github.com/user-attachments/assets/834e4b3d-15d1-4d31-acf5-f2f4afd90643" />

This means that the background process has started running and SGA or Logical area has been created. 

Step 4: Now we can finally create the pfile. The pfile will be named initprod.ora.
code: create pfile from spfile;

<img width="642" height="286" alt="image" src="https://github.com/user-attachments/assets/24a4f117-37c3-4b8a-add7-96075666e61f" />

## Important file locations

Parameter file location-  /u01/app/oracle/product/19.0.0/dbhome_1/dbs (in short oracle home then inside dbs).

Data file location- /u01/app/oracle/oradata/PROD/ (in short oracle base then inside sid meaning PROD)

## Q. What is oracle base and oracle home?
Ans: Oracle home is the file location where we have installed the oracle application. So for us this file location "/u01/app/oracle/product/19.0.0/dbhome_1" is oracle home. Remember the zip file we unzipped it in this location.

Now the oracle base location is this "/u01/app/oracle/". In this base location all our database binaries are stored in this location like data file, control file, redo log file. These files they links to my home location because that's where my database is created, so parameter file is in y home location.

## Q. Can we have multiple oracle base in one server?
Ans: Yes, we can have but as per Oracle we shouldn't have multiple oracle base in one server.  But we can have multiple home location in one base of oracle.

## Q. Why do we need multiple home location?
Ans: Right now we are using oracle version 19c so we are using the folder named 19.0.0, but in the future we may need other versions of oracle. So till the product folder it will be same but after that we need new folder with the name of the Oracle version we are installing. For example we are installing oracle 12 c for that we need  home location like this "/u01/app/oracle/product/21.0.0/dbhome_1". 

We need  multiple home location because we can connect to different versions of oracle using multiple home locations.

