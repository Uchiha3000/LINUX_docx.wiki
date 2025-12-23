# Architecture Part 5

## Q. What happens in nomount, mount and open state of a database?
Ans: In the nomount state of a database the logical process and background process is created. The logical process structure is created when the system reads the parameter file i.e. spfile, if spfile not present then pfile.   

In  mount state  of the database the system reads the control files.

In open state of the database all the Data files are read by the system. If even one file is missing then the database will not open.

## Q. How will the system know how many data files are there to be read by the system in the open state of the database?
Ans: The system read the control file in the mount state of the database, and the control file has the metadata of Data file. So that is how the system knows how many Data files are  supposed to be on the open state of database. 

## Control file multiplex

There are two ways to multiplex a control file:-
1. If the database was started using spfile.
2. If the database was started using pfile.

## Q. How many control files are there and their location?
code: show parameter control_files

<img width="768" height="256" alt="image" src="https://github.com/user-attachments/assets/5a228abc-0f8b-4337-a68d-d33645aee84b" />

There are two control files in opur database right now, and their locations are "/u01/app/oracle/oradata/PROD/control01.ctl" and  "/u01/app/oracle/fast_recovery_area/PROD/control02.ctl"

## Q. How will the two control file work, will the CKPT process write in them one at a time or both at the same time?
Ans: It will write the same content at the same time.

## Q. How to create another control file or multiplexing control file using spfile?
Ans: 
Step 1: Open two terminals, login to on of the terminal as sys user in sql and on the other terminal open dollar prompt of LINUX.

Step 2: In the dollar prompt terminal, create a directory called control file in this location "/u01/control". This will be your new control file location.

code: mkdir /u01/control

<img width="387" height="31" alt="image" src="https://github.com/user-attachments/assets/c0942d0a-a73e-4a62-889a-514e58be782c" />

Step 3: In the second terminal set the system to the location of your previous control file location and your new control file location. This changes should be done in spfile.

code: alter system set control_files='/u01/app/oracle/oradata/PROD/control01.ctl','/u01/app/oracle/fast_recovery_area/PROD/control02.ctl','/u01/control/control03.ctl' scope=spfile;

<img width="1626" height="100" alt="image" src="https://github.com/user-attachments/assets/40b017aa-a425-4bf5-b858-375a30173747" />

Step 4: Since the changes are done in spfile now, we need to restart the database since the database was already running from the spfile, so new changes won't be shown unless we restart the database. 

<img width="294" height="108" alt="image" src="https://github.com/user-attachments/assets/9a09b2b6-bcc0-4347-aa8d-93b641c81d88" />

Step 5: Now in this step we are copying the control file from other location and pasting it with a new name in new location that we created.

code: cp/u01/app/oracle/oradata/PROD/control01.ctl /u01/control/control03.ctl

<img width="893" height="138" alt="image" src="https://github.com/user-attachments/assets/98d91b7c-0d48-4a26-a7df-ae1750af9d22" />

Step 6: Now if we restart the database and check we can see that three control files.

<img width="826" height="400" alt="image" src="https://github.com/user-attachments/assets/1e4317f4-0e23-472b-8890-d7f9ea10f194" />

## Q. How many ways are there for us to start our database using pfile?
Ans: There are two ways:-

1. Since the database uses spfile as default for starting. So if we rename it the system can't find the spfile, thus forcing it to use pfile to start the database. 

2. The second way is to use pfile using SQL command.
code: startup pfile=/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora

## Q. How to create another control file or multiplexing control file using spfile?
Ans: Since the control files is already created in the location '/u01/control/control03.ctl' we don't need to do it again. So we do this:-

Step 1: Go to the terminal where LINUX is already open and go to the file location '/u01/app/oracle/product/19.0.0/dbhome_1/dbs'.

code: cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs

<img width="622" height="22" alt="image" src="https://github.com/user-attachments/assets/1c514a04-4df5-442f-9ef6-4af9383ee552" />

Step 2: Check if you already have pfile, if you have just edit the pfile's control file location. 

code: vi initprod.ora

<img width="389" height="49" alt="image" src="https://github.com/user-attachments/assets/47b59ae2-62c2-4597-900a-dd9ea748ea44" />

<img width="1426" height="872" alt="image" src="https://github.com/user-attachments/assets/95b38735-7f15-403f-8538-ec8fce0d9a7c" />

The new control file location is in the green box.

Step 3: Go to the SQL prompt terminal and shutdown the database.

code: shu immediate

<img width="316" height="75" alt="image" src="https://github.com/user-attachments/assets/9319525f-56ac-44af-8cdf-3a1ac26e9e44" />

Step 4: Start the database using this command.

code: startup pfile=/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora 

<img width="714" height="175" alt="image" src="https://github.com/user-attachments/assets/59b0e79a-c9a2-4666-a00e-6724efdf0696" />
  
Step 5: After the database opens check if the database is opened by pfile.

code: show parameter spfile

<img width="718" height="91" alt="image" src="https://github.com/user-attachments/assets/ff6d910e-3bd1-4249-a1d0-5e193aa1278e" />

Since the spile location is empty then we can assume it has successfully started the database using pfile.  
Step 6: Now check your control files locations.

code: show parameter control_files

<img width="813" height="201" alt="image" src="https://github.com/user-attachments/assets/73299699-e6db-451c-b733-3ff85964d12c" />

Now as you can see there are three control files.  

## Q. Can we create a control file while our database is running with pfile?
Ans: No, we can't create a control file while our database is running with pfile because the scope only exists for spfile, memory and both.

## Q. How to create another control file using pfile?

Step 1: First of all close the database in SQL terminal.

Step 2: Go to the dollar prompt termnal and open the pfile named 'initprod.ora'. 

code: vi initprod.ora

<img width="384" height="53" alt="image" src="https://github.com/user-attachments/assets/c57c81a0-c27e-4bc5-b1c8-009b1b369751" />

Step 3: In the pfile edit the control file location by adding the new control file location i.e. '/u01/control/control04.ctl'. Then save it.

<img width="1841" height="955" alt="image" src="https://github.com/user-attachments/assets/7f1450cf-211f-48d8-958a-2f992a183d08" />

Step 4: Now make a copy of control03.ctl file and rename it as control04.ctl

code: cp /u01/control/control03.ctl /u01/control/control04.ctl

<img width="791" height="65" alt="image" src="https://github.com/user-attachments/assets/e17349ee-400c-401d-96c1-61f92ef98c3e" />

Step 5: Go to the SQL prompt and open the database using pfile.

code: startup pfile=/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora

<img width="700" height="180" alt="image" src="https://github.com/user-attachments/assets/fa69b890-79a3-41af-9ab9-a36b55fef6cd" />

Step 6: Check whether the database was started using the pfile or not.

code: show parameter spfile

<img width="713" height="110" alt="image" src="https://github.com/user-attachments/assets/8ec43286-38b9-42ad-a7d8-762084336f26" />

Step 7: Check the control files.

code: show parameter control_files 

<img width="810" height="181" alt="image" src="https://github.com/user-attachments/assets/a2a2332f-37a1-42a8-84fa-8adf65d712cc" />

## What are logical and physical things? Show their hierarchy ?
Ans: Oracle Data blocks have control over OS Data Block, multiple Oracle Data Block combine to form Extend, multiple Extend combine to form Segment, multiple Segment combine to Table Space, multiple Table space combine to form Database.  Inside table space we have a physical Data File. 
From the image below we can identify which are physical and logical.

<img width="767" height="677" alt="image" src="https://github.com/user-attachments/assets/66487bc1-790d-47a0-9931-6674f9220288" />

## Which tablespace contain which file and their name?
Ans: We can find it out using the the dynamic view named dba_data_files.

Step 1: View he columns of the view named dba_data_files.

code: desc dba_data_files

<img width="805" height="327" alt="image" src="https://github.com/user-attachments/assets/1db5346a-9eae-4500-88f9-c0cc90e12456" />

Step 2: Set the column sizes.

code: col file_name for a30
code: col tablespace_name for a30

<img width="339" height="36" alt="image" src="https://github.com/user-attachments/assets/e1266b6c-4034-4230-9821-efc8e0ff36e4" />

Step 3: Check the columns.

code:  select file_name, tablespace_name, bytes/1024/1024 "Size in Mb" from dba_data_files;

<img width="804" height="335" alt="image" src="https://github.com/user-attachments/assets/e97f5ed4-47c4-4117-bed0-d80288d7cd00" />

## How to create a tablespace ?
Ans: 

Step 1: Create the tablespace using this command.

code: create tablespace shadata datafile '/u01/app/oracle/oradata/PROD/shadata01.dbf' size 10M;

<img width="870" height="58" alt="image" src="https://github.com/user-attachments/assets/96143c16-8c8d-4729-8abd-1c080c580532" />

Step 2: Check if the tablespace has been created or not.

code:  select file_name, tablespace_name, bytes/1024/1024 "Size in Mb" from dba_data_files;

<img width="820" height="402" alt="image" src="https://github.com/user-attachments/assets/adcc9b2c-b838-4c69-a48d-978d79f7fc8c" />

Step 3: Check if the file exits in dollar prompt.

code: ls -l /u01/app/oracle/oradata/PROD/

<img width="632" height="299" alt="image" src="https://github.com/user-attachments/assets/c9efb80e-52ad-4293-8f6c-a6204a974857" />
