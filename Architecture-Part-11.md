# Architecture Part 11

## Create a new user and grant that user all the privilege and roles that Hr user has?
**Step 0: Create a new user.**

code: create user john identified by oracle quota unlimited on users;

<img width="662" height="76" alt="image" src="https://github.com/user-attachments/assets/9df08c9d-23de-4e04-b03a-c9f818310809" />

**Step 1: Check all the system privilege, object privilege and roles that Hr user has.**

* Checking for system privilege

code: desc dba_sys_privs

code: col grantee for a20

code: col privilege for a20

code: select grantee, privilege from dba_sys_privs where grantee like 'HR';

<img width="819" height="452" alt="image" src="https://github.com/user-attachments/assets/d4048ba3-85af-43f6-b948-a5943881af7a" />

* Checking for object privilege

code: desc dba_tab_privs

code: col grantee for a20

code: col privilege for a20

code: col table_name for a20

code: col owner for a20

code: col grantor for a20

code: set line 150

code: select grantee, privilege, table_name, owner, grantor from dba_tab_privs where grantee like 'HR';

<img width="778" height="264" alt="image" src="https://github.com/user-attachments/assets/6de715b9-37de-48a8-8a76-18276ee1f5de" />

<img width="323" height="100" alt="image" src="https://github.com/user-attachments/assets/c21a71e8-bcc1-48a1-89ba-43ce2af03a24" />

<img width="965" height="138" alt="image" src="https://github.com/user-attachments/assets/055b1f45-1751-4a21-b9cd-217503cd9917" />

* Checking for roles

code: desc dba_role_privs

code: col granted_role for a20

code: select grantee, granted_role from dba_role_privs where grantee like 'HR';

<img width="1110" height="225" alt="image" src="https://github.com/user-attachments/assets/7aa348b8-3300-42d7-bac5-82df43907c30" />

<img width="741" height="112" alt="image" src="https://github.com/user-attachments/assets/28c674b7-0869-418b-93a1-335e8afa987e" />

[Note: Now giveing all these privilege manually can lead to mistake so we automate it using a script file.]

**Step 2: Create a script file**

(In dollar prompt) code: vi jprivs.sql

(Inside the jprivs.sql file) code:

set echo off
set heading off
set underline off
set feedback off
set verify off
set pagesiz 0
create user tom identified by oracle quota unlimited on users;

spool /home/oracle/john.sql
select 'grant ' || privilege||' to tom;' from dba_sys_privs where grantee like 'HR';
select 'grant ' || privilege || ' on ' || owner||'.'||table_name||' to tom;' from dba_tab_privs where grantee like 'HR';
select 'grant ' ||granted_role|| ' to tom;' from dba_role_privs where grantee like 'HR';
spool off

set echo on
set heading on
set underline on
set feedback on
set verify on
set pagesize 100

@/home/oracle/john.sql

select grantee, privilege from dba_sys_privs where grantee like 'TOM';
select grantee, owner, table_name, privilege from dba_tab_privs where grantee like 'TOM';
select grantee, granted_role from dba_role_privs where grantee like 'TOM';



~                                                                                                                                                 
~                                                         

<img width="1672" height="916" alt="image" src="https://github.com/user-attachments/assets/3c26e9da-ae9c-469d-be73-621ce28f378b" />



[Note: Since we are creating a user inside the script file you can avoid step 0 if not remove the create user line from jscript.sql file. 

<img width="1674" height="916" alt="image" src="https://github.com/user-attachments/assets/3efacdb0-cd80-4e48-9951-aa5c3fd33a9f" />

]

**Step 3: Check the results, make sure you have all the system privilege, object privilege and roles that Hr user had and now your new user also has it.**

<img width="657" height="780" alt="image" src="https://github.com/user-attachments/assets/65594d35-d111-4e2f-8eff-d007b24c1b22" />

<img width="1102" height="853" alt="image" src="https://github.com/user-attachments/assets/9d5bd486-bff8-484f-a0cc-feec5f6d786c" />

<img width="1243" height="837" alt="image" src="https://github.com/user-attachments/assets/bd1e74f2-6108-48c7-83ad-7a9a24ad6610" />

<img width="1366" height="731" alt="image" src="https://github.com/user-attachments/assets/ca25315b-7f2f-4aa3-8e73-9160ee470380" />

## What is profile in SQL?
Ans: A profile is a set of limits on database resources and password rules that can be assigned to users to manage security and performance.

## How to see which user has which profile?
Ans: 

Step 1: Describe the view

code: desc dba_users;

Step 2: Set the columns

code: col username for a20

code: col profile for a20

Step 3: Select the username and profile from the view called dba_users.

code: select username, profile from dba_users;

<img width="937" height="513" alt="image" src="https://github.com/user-attachments/assets/f92f6083-1700-4ea0-8faa-481461b26d88" />

<img width="493" height="357" alt="image" src="https://github.com/user-attachments/assets/c4f9b211-c6de-4137-9bb0-1fe8441c252a" />

<img width="641" height="585" alt="image" src="https://github.com/user-attachments/assets/53e12055-9cc5-4430-ab01-ab0862866114" />

## How to check out the resources and limits of a default profile?
Step 1: Describe the view named dba_profiles.

code: desc dba_profiles

Step 2: Set the columns.

code: col profile for a20

code: col resource_name for a20

code: col limit for a20

Step 3: Check out the default profiles in these columns.

code: select profile, resource_name, resource_type, limit from dba_profiles where profile like 'DEFAULT';

[Note: All users have default profile initially when they are created.]

[Note: Mainly there are two types of resources kernel and password.]

<img width="1069" height="358" alt="image" src="https://github.com/user-attachments/assets/f58c52f8-a6b9-4f5e-b8a3-ec394f0797d7" />

<img width="1395" height="832" alt="image" src="https://github.com/user-attachments/assets/4d3c64b5-9dfc-41f7-9263-9a2a063e13c4" />

## What is Kernel?
Ans: The kernel is the core (heart) of an operating system. It acts as a bridge between hardware and software, controlling how applications access system resources. Simply put the kernel is the central part of an operating system that manages hardware resources and provides essential services to programs. It is a interface between your operating system and the hardware of the computer.

The kernel is responsible for:

* Process management → CPU scheduling, multitasking

* Memory management → RAM allocation, virtual memory

* Device management → Communication with hardware (drivers)

* File system management → Reading/writing files

* System calls → Interface for applications to request services

* Security & access control → Permissions and isolation


## What is password?
Ans: 