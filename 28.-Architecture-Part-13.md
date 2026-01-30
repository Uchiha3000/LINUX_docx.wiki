# Architecture Part 13

## Creation of Database manually using putty

Step 1: Connect your putty with your system. Open your putty and in host name give the ip address **10.104.190.158** of your machine in which you want the database to be created. Then login as oracle and password as oracle. 

<img width="1047" height="742" alt="image" src="https://github.com/user-attachments/assets/9a327457-a463-4065-8667-db5a25b5ca41" />


Step 2: Now your putty is connected. Check your current databases.

code: cat /etc/oratab

<img width="827" height="534" alt="image" src="https://github.com/user-attachments/assets/79da2939-2065-43b8-b6fc-7a69d3234a18" />

<img width="779" height="708" alt="image" src="https://github.com/user-attachments/assets/04e00863-177f-4e3c-b0fc-9958fb0cbbc7" />

Step 3: To create a new database go in this file "/etc/oratab".

code: vi /etc/oratab

<img width="657" height="188" alt="image" src="https://github.com/user-attachments/assets/d433c8a5-4f2f-4cd9-9547-fbd7cf18a8fa" />

Step 4: Inside the file oratab copy the line "prod:/u01/app/oracle/product/19.0.0/dbhome_1:N" and paste it, but replace the prod with new database name here we are setting the new database name as amazon. So "amazon:/u01/app/oracle/product/19.0.0/dbhome_1:N".

<img width="960" height="697" alt="image" src="https://github.com/user-attachments/assets/db3caf26-cf5c-4405-ab90-71187af13140" />

Step 5: Check if the file is saved correctly or not.

code: cat /etc/oratab

<img width="910" height="586" alt="image" src="https://github.com/user-attachments/assets/8b7bf8a4-419b-42b3-b0d2-0f6896d458cc" />

Step 6: Next for this amazon database we have to create a pfile. So go to the file location and copy and paste the pfile for prod database and rename it for amazon database.

code: cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs

code: cp initprod.ora initamazon.ora


<img width="958" height="665" alt="image" src="https://github.com/user-attachments/assets/56d0df04-d644-452d-9050-0952e468f521" />

Step 5: Now we make changes inside the initamazon.ora pfile.

<img width="952" height="1001" alt="image" src="https://github.com/user-attachments/assets/5884bb7a-feb3-438c-829e-1f8d8bdf38a2" />

So where ever there is prod written ne need to change it to amazon since it is our new database name.

So inside the editor type.

code: esc + :%s/prod/amazon

[Note: This changes the **"prod"** words with **"amazon"** inside the editor.]

code: esc + :%s/PROD/AMAZON

[Note: This changes the **"PROD"** words with **"AMAZON"** inside the editor.]

<img width="1919" height="807" alt="image" src="https://github.com/user-attachments/assets/6e19f4cf-0df0-4169-86da-2b78e376ba3b" />


Now as you can see all prod words are replaced with amazon word.

Step 6: Now inside the editor change the control file locations from three to two make sure there are two control file location.

<img width="951" height="896" alt="image" src="https://github.com/user-attachments/assets/dda2a614-87b2-4b6a-8cf4-b374d2aa8baa" />

Step 7: Open a second terminal and create the same file locations where the control file exists.

code: mkdir /u01/app/oracle/oradata/AMAZON/

code: mkdir /u01/app/oracle/fast_recovery_area/AMAZON/

<img width="1918" height="437" alt="image" src="https://github.com/user-attachments/assets/b5d5d96b-12b7-4c0f-ab30-e9f07af91ed9" />

Step 8: Next we have to create the file location for audit file destination.

<img width="941" height="916" alt="image" src="https://github.com/user-attachments/assets/11523bf0-c7fa-452d-9539-6f8499a56278" />

code: mkdir -p /u01/app/oracle/admin/amazon/adump

<img width="1041" height="164" alt="image" src="https://github.com/user-attachments/assets/01943f41-ffbc-453a-991a-bde4fd80c4bd" />

Step 9: Next we set up the environment and set up the password file.

code: . oranev 

code: amazon

code: orapwd file=$ORACLE_HOME/dbs/orapwamazon password=Welcome#123 entries=5 force=y

[Note: Here file reprets the password file location, in password we set the password, entries represent how many max sysdba user will join, here it is 5 but we can change it to 500, for 500 sysdba user. And since we are force fully creating the file so force=y.]

Step 10: Now check for new password file creation.

code: ls -rtl

<img width="835" height="313" alt="image" src="https://github.com/user-attachments/assets/c4ecf307-5b30-4f3b-b58d-d527ab504154" />

Step 11: Now we login to sql as sys user.

code: sqlplus sys/Welcome#123 as sysdba 

<img width="771" height="213" alt="image" src="https://github.com/user-attachments/assets/e2a6f9f9-3c35-4ecb-bdbe-9be749eb6c16" />

Step 12: We start the database in nomount state.

code: startup nomount

<img width="465" height="204" alt="image" src="https://github.com/user-attachments/assets/94e72c3c-55f1-4ff2-9e44-cab21864ddeb" />

Step 13: Create the file createdb_amazon.sql.

code: vi createdb_amazon.sql

<img width="1919" height="1143" alt="image" src="https://github.com/user-attachments/assets/be78bd00-7507-432f-b5e3-8362f5eeebdf" />

[Note: Here sir gave a createdb_amazon.sql file but since I couldn't get it from LINUX I opened it in windows copied all the contents of the file, went to LINUX and created a same file with the same name and pasted all the contents.]

Make sure all database name are replaced with amazon. Plus make sure to checkout and understand all file location.
 
Step 14: Check these file locations and make sure they are empty.

code: ls -rtl /u01/app/oracle/fast_recovery_area/AMAZON/

code: ls -rtl /u01/app/oracle/oradata/AMAZON/

<img width="1493" height="197" alt="image" src="https://github.com/user-attachments/assets/70048254-1d7f-4f08-a077-626312e31c92" />

Step 15: Now run the file

code: @/home/oracle/createdb_amazon.sql

<img width="455" height="99" alt="image" src="https://github.com/user-attachments/assets/1a51ce54-0d4d-4844-b474-2a4edc15c245" />

Step 16: We run this SQL file, it will take time.

code: @SORACLE HOME/rdbms/addin/catalog.sql

Step 17: We run this SQL file, it will take time and after it is done, our database will be created. 

code: @?/rdbms/admin/catproc.sql

## What does the password file contain 'orapwprod'?
Ans: It contains the password of sysdba users password.

## What is this character set?
Ans: A character set tells Oracle how to store and interpret text data (letters, numbers, symbols, emojis, different languages).

It decides:

* Which languages are supported

* How many bytes a character uses

* Whether emojis & special symbols work

<img width="1912" height="946" alt="image" src="https://github.com/user-attachments/assets/8fd47081-c1a2-42c4-803a-f9a100bf8d59" />

