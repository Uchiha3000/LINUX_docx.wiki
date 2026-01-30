# Architecture Part 7

## Q. What does the system01.dbf contain?
Ans: In system01.dbf of Data File we store Data Dictionary data physically.

## Q. What do we store of sysaux01.dbf in Data File?
Ans: In sysaux01.dbf in Data File we store hourly snapshot of Database.

## Q. What do we store of undo01.dbf in Data File?
Ans: Every time we do a transaction, the old values are stored in undo01.dbf. So that when every time we rollback the old values are taken from undo01.dbf and pasted in the original location. Now if we commit then the values stored in the undo01.dbf will be deleted.

## Q. What is the use of temp01.dbf in Data File?
Ans: Whenever we do some sorting or calculation or having clause in query if the PGA doesn't have any space then we use temp01.dbf. It is a temporary file.

## Q. What do we store of user01.dbf in Data File?
Ans: Whatever a user makes table or stores record in that table, that table and record information are stored in user01.dbf file. Even if a user makes a new user, the new user data is stored in it.

## Q. In depth understanding of physical and logical in Database Architecture?
Ans: 

OS Data Block: At the end of the day computer only understands binary language. When  we install OS, we also create OS Data block. It manages tracks and sectors. It is a physical block. 

Oracle Data Block: In hierarchy Oracle Data Block goes above OS Data Block. It is a logical data block that Oracle created it self to store its data because it doesn't want to store its data in OS Data Block.

Extend: Multiple Oracle Data block likely 3 to 5, combine to form Extend. 

Segment: 3 to 4 Extends combine to form Segments. 

Tablespace: 3 to 4 Segments combine to form Tablespace. 

Data Files: These files like System01.dbf, sysaux01.dbf, undo01.dbf, temp01.dbf and users01.dbf they are all stored under individual table space. Each data file should be under a tablespace it is compulsory. It is a physical entity.

Database: Combination of multiple tablespace form a Database. DB are always logical entity. 

<img width="820" height="785" alt="image" src="https://github.com/user-attachments/assets/ccd791de-10e4-4bf2-ba91-8448640ca0c6" />

## Q. How to check our data files in SQL and LINUX?
Ans: 

In LINUX dollar prompt:-

code: cd /u01/app/oracle/oradata/PROD/

code: ls -l

<img width="827" height="522" alt="image" src="https://github.com/user-attachments/assets/93108dbd-303d-4ce6-bd8d-cf9464c20df1" />


In SQL the code would be:-

code: desc dba_data_files  

<img width="786" height="402" alt="image" src="https://github.com/user-attachments/assets/16d8c96f-d191-49f3-85d6-4f6578138799" />

code: col file_name for a20

code: col tablespace_name for a20

code: select file_id, file_name, tablespace_name, bytes/1024/1024 "Size in MB", online_status from dba_data_files;

<img width="1145" height="509" alt="image" src="https://github.com/user-attachments/assets/75c39202-9503-4ccb-aaa6-7f642833e6aa" />

## Q. How many types of data files are there in tablespace?
Ans: They are small file and big file. By default we create small file. 
 
## Q. How many datafiles can be stored in tablespace?
Ans: There are 1022 number of data file that can be stored in a tablespace, or can be created in a single tablespace.

## Q. What is the maximum size of one data file?
Ans: If 1 Oracle Data Block size is of 8kb then 1 datafile size will be 32 GB. If 1 Oracle Data Block size is of 4kb then 1 datafile size will be 14 GB. It depends on Oracle Data block size. 

## Q. How to create tablespace and a small file in it?
Ans: 

code: create tablespace icwr datafile '/u01/app/oracle/oradata/PROD/icwr01.dbf' size 10M ;

[create tablespace tablespace-name datafile 'new-project-file-path' size 10M ;]

<img width="838" height="149" alt="image" src="https://github.com/user-attachments/assets/c74290ac-3965-4eb9-8317-bb5a5677ea80" />

In the second terminal where dollar prompt is open go to the file PROD file location.

code: cd /u01/app/oracle/oradata/PROD

code: ls -l 

<img width="681" height="350" alt="image" src="https://github.com/user-attachments/assets/892bfa24-e6de-4609-9f73-a3e84c82c986" />

## Q. How to check the tablespace name under which the newly created data file exists.

code: select file_id, file_name, tablespace_name, bytes/1024/1024 "Size in MB", online_status from dba_data_files;

<img width="1059" height="684" alt="image" src="https://github.com/user-attachments/assets/0f4431b2-ff09-42e4-9b00-9158b7043d43" />

## How to create another datafile under the ICWR tablespace?
code: alter tablespace icwr add datafile '/u01/app/oracle/oradata/PROD/icwr02.dbf' size 20M autoextend on maxsize 200M; 

<img width="1114" height="812" alt="image" src="https://github.com/user-attachments/assets/a79b4958-d1e5-495e-b4e4-246edb277dbc" />

## Q. In the code "alter tablespace icwr add datafile '/u01/app/oracle/oradata/PROD/icwr02.dbf' size 20M autoextend on maxsize 200M;" why is **autoextend on maxsize 200M;** important?

Ans: Here our datafile size is set to 20 mb, but while the system writes in the icwr02.dbf datafile and fill up the whole 20 mb space, then the datafile size will auto extend upto 200mb space. It won't directly extend up to 200mb but it will continuously increase the space by 20mb. The file size will go like this 20mb, 40mb, 60mb, 80mb......200mb.

## Q. How to resize a already created datafile?
code: alter database datafile '/u01/app/oracle/oradata/PROD/icwr02.dbf' resize 50M;

Next check the datafile size has been resized to 50mb.

code: select file_id, file_name, tablespace_name, bytes/1024/1024 "Size in MB", online_status from dba_data_files;

<img width="1140" height="790" alt="image" src="https://github.com/user-attachments/assets/9014f286-db2a-44eb-aed6-c76f72b6ed8a" />

## Q. What does this online column represents in the view dba_data_files?

<img width="1183" height="682" alt="image" src="https://github.com/user-attachments/assets/5aac82ce-1d7b-4a29-81b3-c9c083bcc0e9" />

Ans: This online means that we can still input data in the tablespace.  Offline means that we can't insert, update, delete in this tablespace.

## Q. How to offline and online a data file?

**OFFLINE**

code: alter tablespace icwr offline;

<img width="1078" height="783" alt="image" src="https://github.com/user-attachments/assets/5ed29689-ca5d-4420-a63a-7ab59add202c" />

**ONLINE**

code: alter tablespace icwr online;

<img width="1133" height="789" alt="image" src="https://github.com/user-attachments/assets/121e0246-a125-45bb-aa1b-3de1a293ae1e" />

## Q. How to delete tablespace including all its content and data file?
code: drop tablespace icwr including contents and datafiles;

<img width="544" height="96" alt="image" src="https://github.com/user-attachments/assets/f5ac729b-0b22-4876-a3f7-94b7d66cfb12" />

<img width="1123" height="519" alt="image" src="https://github.com/user-attachments/assets/4dea3e2d-4904-4bce-83d5-4dcd35ec3b20" />

[Note: The default tablespace that are already there, can't be deleted but the tablespace that we make can be deleted. AMong the data files we cannot delete system & sysaux files.]

## Q. How to find out the size of our database or all data file?

With static view named dba_data_files:-

code: select sum(bytes)/1024/1024 "Size in MB" from dba_data_files;

<img width="634" height="169" alt="image" src="https://github.com/user-attachments/assets/0b5cf385-288e-4d01-a816-0c7c547803e6" />

## Q. Display the data file name, location and tablespace number?
Ans: 

Step 1:  With dynamic view named v$datafile:-

code: desc v$datafile 

code: col name for a20

code: select name, ts# from v$datafile;

<img width="650" height="672" alt="image" src="https://github.com/user-attachments/assets/fbc89308-8ef1-4888-8288-02d7670b66ee" />
<img width="479" height="540" alt="image" src="https://github.com/user-attachments/assets/cc41c25f-9c8c-4bd9-97ec-68ee0b456bce" />


Step 2: With dynamic view named v$tablespace:-

code: desc v$tablespace

code: select e.name, e.ts#, d.name from v$tablespace e, v$tablespace d where e.ts#=d.ts#;

<img width="804" height="201" alt="image" src="https://github.com/user-attachments/assets/27bc2757-4261-4aa6-81ee-fe9c68babde2" />

<img width="837" height="285" alt="image" src="https://github.com/user-attachments/assets/81ca898f-f29c-4cb3-ad1f-c01da4280a4c" />

## Q. Difference between small file and big file ?
Ans: 

**Big file**

* In 1 tablespace there can only be 1 big data file.

* For a big file we can create it of any size. There  is no restriction for big file size, we can even create a big file of 1 tb. So no limitation of extension that we face in small file. 

**Small File**

* In 1 tablespace there can only be 1022 small data file.

* For a small file we can only store upto 32 gb. We can create another small data file to utilize the remaining space. 

## Q. How to check if a big file is present in the database or not?
code: select ts#, name, bigfile from v$tablespace;

<img width="493" height="284" alt="image" src="https://github.com/user-attachments/assets/72dd41ef-746f-4b06-b6c3-229b8d4de149" />

 
## Q. How to create a tablespace along with big file in it?
Ans:

code: create bigfile tablespace supriya datafile '/u01/app/oracle/oradata/PROD/supriya01.dbf' size 512M;

<img width="945" height="352" alt="image" src="https://github.com/user-attachments/assets/4d56585d-6db6-48e1-8b4b-76803db87914" />

 
[The first name after mentioning tablespace is the tablespace name while the name in the file path is file name. Although there is no limit to extension in big data file we need to write the code for extension.]

## Q. How to delete a datafile?
Ans: 