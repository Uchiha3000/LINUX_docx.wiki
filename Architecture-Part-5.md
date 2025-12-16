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

## Q. How will the two control file work, will the CKPT process write in them one at a time o both at the same time?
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

 