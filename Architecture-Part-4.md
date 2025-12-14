# Architecture Part 4

<img width="857" height="580" alt="image" src="https://github.com/user-attachments/assets/625ed8c0-1764-4774-8038-4d195545d854" />


In Redo log there are three groups and these three groups has one member each by default. DDL and DML statements are written in these members by LGWR process after 3 seconds. 

We create another log group member for each of these groups because there are important log file and these log files are used when our instances crashes, that is when our Redo Log play a vital role in our Database system. 

## Q. How to create another log member in Redo log group?
Ans: As we know that LGWR process copies all new queries that are in Redo Log buffer and writes them in Redo Log file. Now the interesting part is that LGWR process writes these queries in the default member of the group. If there are two members in the group then it will write the same content in both the members at the same time. 

## Q. Why are both the member file location different?
Ans: These member files will not be in the same file location because if the member 1 file encounters some problem like crashing out, etc.  Then we will have member 2 file as a backup. 
These locations vary, sometimes it may be different hard drive, sometimes it may be different server depending on the security.  

## Q. What are the three states of member log file?
Ans: the three states of log file active, inactive and current.

* Active state- The member log file is active when the LGWR process is writing in it.
* Inactive state-

## Q. What does it mean for a log group member if the group is of 10 mb size?
Ans: It means that each member of the log group has a size of 10 mb.

## Q. What is log switch?
Ans: If all the members files in group 1 have fully exhausted their space then LGWR process will start writing in Group 2, making group 1 state current and group 2 state active. This process is know as log switch.
 
## Q. How to create another Redo log group in Redo Log file?
