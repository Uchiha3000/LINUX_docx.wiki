# Architecture Assignment 1 : PARAMETER & PASSWORDFILE

## Q. Create pfile from spfile to location '/home/oracle/init<sid.ora>'
Step 1: Create two terminal, in one terminal login to SQL prompt as sys user and on the other terminal keep the LINUX open in dollar prompt.
 
Step 2: In the SQL terminal open the database and type "Create pfile from spfile".

<img width="418" height="94" alt="image" src="https://github.com/user-attachments/assets/4c41bf08-467d-4892-bc65-a07c08b48173" />

Step 3: Check if the pfile is created or not by going to dbs directory location and checking it's long list .

code: cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
code:  ls -l

<img width="749" height="198" alt="image" src="https://github.com/user-attachments/assets/51a6fc99-d46a-4ae4-a372-f7b37bf0b0a0" />

Step 4: Once confirmed that the pfile is created copy the pfile to the new location.

code: cp /u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora /home/oracle/initprod.ora

<img width="994" height="29" alt="image" src="https://github.com/user-attachments/assets/dbf4e6dd-c3db-4831-8d0d-a9ce9c965e23" />

Step 5: Check if the pfile is created or not. 

code: -l /home/oracle

<img width="643" height="273" alt="image" src="https://github.com/user-attachments/assets/635c4c06-31d8-4601-b599-31b429e8c34e" />

Here you can see that the pfile has been successfully copied.
 


## Q. Create password file with sys password as oracle1

## Q. Create parameter file in different location /u0l & start the DB to up and running condition.

Step 1: From the dollar prompt copy the pfile from old location to a new location.

code: cp /u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora /u01/initprod.ora

<img width="978" height="32" alt="image" src="https://github.com/user-attachments/assets/71e2b7d6-3952-46f0-a5ec-ca34000faa24" />

Step 2: Check the new pfile location.

code: ls -l /u01

<img width="679" height="213" alt="image" src="https://github.com/user-attachments/assets/ab8aba15-5503-48eb-bd57-8b35a1011582" />

Step 3: Go to SQL prompt terminal and shutdown the database.

code: shu immediate

<img width="330" height="150" alt="image" src="https://github.com/user-attachments/assets/9ca1f80e-5a72-4cee-9270-b9296beb46f3" />

Step 4: Restart the database using the pfile from new location. 

code: startup pfile=/u01/initprod.ora

<img width="469" height="235" alt="image" src="https://github.com/user-attachments/assets/7380082d-e8e2-4299-b7c5-6005ad764752" />

Step 5: Check if the databse has started using pfile or not. If the spfile value retrn empty then that means that the database is started using pfile.

code: show parameter spfile 

<img width="751" height="159" alt="image" src="https://github.com/user-attachments/assets/38cd3f1e-b8b7-4484-b14b-f2d87a87ccd2" />

## Q. How to check all parameters associated with database?
Ans: This view will show all the parameters that are set in our database. Remember this view only works if our database is open.

code: desc v$parameter

<img width="735" height="405" alt="image" src="https://github.com/user-attachments/assets/1669b31a-1b54-4d6b-8458-40d26d0b876a" />

## Q. How to change specific parameters with Scope-both/spfile/memory?
Step 1: Change the database starting from pfile to spfile and check wheather the database  has been started using spfile or not.

code: shu immediate
code: startup
code: show parameter spfile;

<img width="902" height="456" alt="image" src="https://github.com/user-attachments/assets/f4717228-5d43-4f3f-ab6f-1ee6bf06b792" />

Step 2: We will change the parameter named 'OPEN_CURSOR'. Find the value of open_cursor.

code: select name, value, issys_modifiable from v$parameter where upper(name)='OPEN_CURSORS';  

<img width="902" height="114" alt="image" src="https://github.com/user-attachments/assets/5ff2622b-a990-4172-ab55-9532d17ba8b0" />

Step 3: Change the open_cursor value from 350 to 400 in memory and check.

code: alter system set open_cursors=400 scope=memory;
code: select name, value, issys_modifiable from v$parameter where upper(name)='OPEN_CURSORS';

<img width="893" height="301" alt="image" src="https://github.com/user-attachments/assets/2ff8bdaa-4441-4ed1-8752-833a3cd3a0df" />

Step 4: Change the open_cursor value from 400 to 200 in spfile and check.

code: alter system set open_cursors=200 scope=spfile;
code: select name, value, issys_modifiable from v$parameter where upper(name)='OPEN_CURSORS';
code: shu immediate
code: startup
code: select name, value, issys_modifiable from v$parameter where upper(name)='OPEN_CURSORS';

<img width="886" height="245" alt="image" src="https://github.com/user-attachments/assets/12da935d-c50e-440f-af4b-c6fb4c3d7589" />

As you can see the value of parameter hasn't changed because to change the parameter value using spfile we need to shutdown the Database and restart it again.

<img width="469" height="255" alt="image" src="https://github.com/user-attachments/assets/a13f34bf-2e43-410f-98ee-7ef5d2960dc6" />

As you can see the value of open_cursor parameter ahs changed.

<img width="888" height="135" alt="image" src="https://github.com/user-attachments/assets/3bf6ef25-6c96-42e4-b208-9f2b2ab09241" />

Step 5: Change the open_cursor value from 200 to 250 in both and check.

code: alter system set open_cursors=200 scope=both;
code: select name, value, issys_modifiable from v$parameter where upper(name)='OPEN_CURSORS';

<img width="904" height="207" alt="image" src="https://github.com/user-attachments/assets/395bde32-6e8c-4874-8457-98e2f5ba8e8d" />

## Q. How to check which parameter files required DB bounce for the changes to get reflected?
Ans: By typing the code below we can check which Database parameter require DB Bounce or restarting the database.

code: select name, value, issys_modifiable from v$parameter;

<img width="602" height="524" alt="image" src="https://github.com/user-attachments/assets/fec26470-daa4-4ca3-af7e-afa9ee38a3b7" />
<img width="604" height="281" alt="image" src="https://github.com/user-attachments/assets/32af8448-197b-40a3-ac89-d11ca0316a32" />

The parameters which has a FALSE written in ISSYS_MODIFIABLE column needs the DB Bounce.

##  Q. How to check which parameter files which can be change dynamically ?
code: select name, value, issys_modifiable from v$parameter where upper(issys_modifiable)='IMMEDIATE';

<img width="951" height="269" alt="image" src="https://github.com/user-attachments/assets/ec8e05cc-34e6-4a03-abef-6369695dfd1c" />
<img width="492" height="344" alt="image" src="https://github.com/user-attachments/assets/d1d3ec55-e566-484f-a20c-1416687c25bd" />

##  Q. How to check which parameter files cannot be changed?
code: select name, value, issys_modifiable from v$parameter where upper(issys_modifiable)='FALSE';

<img width="882" height="281" alt="image" src="https://github.com/user-attachments/assets/93007120-5261-4553-b090-c5a119b93f72" />
<img width="748" height="316" alt="image" src="https://github.com/user-attachments/assets/9a39fb4a-ac96-4a24-b619-02141bef5b42" />

