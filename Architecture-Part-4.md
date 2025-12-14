# Architecture Part 4

<img width="857" height="580" alt="image" src="https://github.com/user-attachments/assets/625ed8c0-1764-4774-8038-4d195545d854" />


In Redo log there are three groups and these three groups has one member each by default. DDL and DML statements are written in these members by LGWR process after 3 seconds. 

We create another log group member for each of these groups because there are important log file and these log files are used when our instances crashes, that is when our Redo Log play a vital role in our Database system. 

## Q. How does LGWR process writes in Redo log file?
Ans: As we know that LGWR process copies all new queries that are in Redo Log buffer cache and writes them in Redo Log file. Now the interesting part is that LGWR process writes these queries in the default member of the group. If there are two members in the group then it will write the same content in both the members at the same time. 

## Q. Why are both the member file location different?
Ans: These member files will not be in the same file location because if the member 1 file encounters some problem like crashing out, etc.  Then we will have member 2 file as a backup. 
These locations vary, sometimes it may be different hard drive, sometimes it may be different server depending on the security.  

## Q. What are the three states of member log file?
Ans: the three states of log file active, inactive and current.

* Active state- When log switches from group 1 to group 2, then it makes group 1 active state and group 2 current. 
* Inactive state-
* Current state-  The member log file is current when the LGWR process is writing in it.

## Q. What does it mean for a log group member if the group is of 10 mb size?
Ans: It means that each member of the log group has a size of 10 mb.

## Q. What is log switch?
Ans: If all the members files in group 1 have fully exhausted their space then LGWR process will start writing in Group 2, making group 1 state current and group 2 state active. This process is know as log switch.

## Q. When does CKPT information is generated in Redo log File?
Ans: Whenever LGWR process is writing in log group member, the group creates a sequence number which is then stored in the control file as CKPT information.

## Q. What happens when the log switches a second time filling all of Group 3 with information?

<img width="763" height="455" alt="image" src="https://github.com/user-attachments/assets/7a831fba-73a2-4b29-895c-55750d8e91c5" />

Ans: The it will again switch to group 1 rewriting all the contents of group 1.  

<img width="757" height="702" alt="image" src="https://github.com/user-attachments/assets/5492ae45-f3cf-4b3e-8812-392fdfd9014a" />

## Q. What happens in the current state of member log file?
Ans: When the log switches from group 1 to group 2, the group 2 enters the current state and group 1 enters active state. In the active state of group 1 it archives all it's contents to a different location. So that when the log switches from group 3 to group 1 again, rewriting all contents of group 1 to store new information, none of the data is lost.
  
## Q. How to create another Redo log group in Redo Log file?
## Q. How to create another Redo log member in Redo Log group?

## Q. What are the views for checking log file?
Ans: The two views for checking log file are v$log and v$logfile.

<img width="724" height="307" alt="image" src="https://github.com/user-attachments/assets/3660f421-a265-4032-8b7d-7a5f72beaf5a" />

<img width="798" height="511" alt="image" src="https://github.com/user-attachments/assets/b9d9e737-ca04-4cfc-96e2-ce2d67e2a162" />

## Q. How to check if our database is in archived log mode or not?
Ans: There are two ways to check if archived log mode is turned on or not.

code: archive log list

<img width="570" height="140" alt="image" src="https://github.com/user-attachments/assets/ddc5e5bd-6ef5-4a67-9dbe-3d35d1668691" />

code: select log_mode from v$database;

<img width="381" height="92" alt="image" src="https://github.com/user-attachments/assets/6db59bc4-9b8f-43c2-9983-6fb5c0dbbeae" />

[Note: Sometimes our database is not in archived log mode, then when we overwrite the log file, there will be no backup of those files.] 

## Q. How to turn off archive log mode?
Ans: When our database is running we can't change the archive log mode. To change the archive log mode we need to turn off the database and restart it to mount state. In mount state we can view dynamic view and dynamic view takes data from data dictionary.

code: alter database noarchivelog;

<img width="592" height="227" alt="image" src="https://github.com/user-attachments/assets/81c1eb23-5769-4f7b-b875-0f4555911360" />

<img width="393" height="134" alt="image" src="https://github.com/user-attachments/assets/3f342e20-4abc-4da7-955c-4d11fb47e873" />

## Q. How to turn on archive log mode?
code: alter database archivelog;

<img width="431" height="229" alt="image" src="https://github.com/user-attachments/assets/0e9cc340-9e9d-4b14-8b54-d7a7217de8d0" />

## Q. How to check groups, member, sequence number, status, archive and size of Redo log file?
code: select group#, members, sequence#, status, archived, bytes/1024/1024 "Size in MB" from v$log;

<img width="1001" height="187" alt="image" src="https://github.com/user-attachments/assets/9464f181-c112-4970-99bf-5f5457ff576a" />

[Note: To display the size we are dividing the bytes by 1024 thus showing the size in kb and dividing it again by 1024 it will display in mb.]

## Q. How to switch log group manually?
code: alter system switch logfile;

[Note: As we can generally know that once a log group is filled then he log switches to the next log group, but using this we can switch the log group manually.]
 
<img width="1107" height="457" alt="image" src="https://github.com/user-attachments/assets/58c10904-1926-43db-b6f2-c5fcb2ffba3b" />

As you can see that we have shifted from group 3 to group 1 and as you can see that group 1 has been archived in inactive state and it has not been archived in current state.