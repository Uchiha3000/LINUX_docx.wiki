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
**Ans:** A profile is a set of limits on database resources and password rules that can be assigned to users to manage security and performance.

## How to check users and their profile?
**Step 1:** Describe the view.

code: desc dba_users

**Step 2:** Set the columns and select the columns username and profile.

code: col username for a20
code: col profile for a20
code: select username, profile from dba_users;

<img width="1137" height="720" alt="image" src="https://github.com/user-attachments/assets/ec50557c-5155-41a2-8f24-dbb3de211805" />

<img width="750" height="843" alt="image" src="https://github.com/user-attachments/assets/cef20c17-f90c-4f88-92f1-041ec816f857" />

<img width="792" height="539" alt="image" src="https://github.com/user-attachments/assets/0e7ccc9f-fe00-4383-a932-5623e434b5e5" />


## How to see which user resources has which profile and limit in default profile?
**Ans:**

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
**Ans:** Password is another set of limit other than kernel. 

## What does CPU_PER_SESSION mean in Kernel resources?
<img width="945" height="223" alt="image" src="https://github.com/user-attachments/assets/9b8f7875-599b-49d3-97fb-86d438952d0b" />

**Ans:** In Kernel we can set CPU per session, which means each session will use how much CPU we can decide.

## What does SESSION_PER_USERS mean in Kernel resources?
<img width="945" height="223" alt="image" src="https://github.com/user-attachments/assets/b98524c1-afb6-4926-a252-801a7a701cc6" />

**Ans:** It means limiting the number of devices the user uses to access the database. Suppose the user uses office PC to connect to database, if he is in a party can he access the database from his mobile, no, this "SESSION_PER_USERS" gives us that privilege as a system dba to limits users access into Database from multiple location and devices at the same time.

## What does IDLE_TIME mean in Kernel resources?
<img width="1374" height="840" alt="image" src="https://github.com/user-attachments/assets/623a64ce-67a3-422f-9680-b4a8eef44b95" />

**Ans:** Suppose a users login to database and doesn't use the database for the whole day and goes home, but his system is still logged in. So to prevent that as a system dba we can set 'IDLE_TIME', for example if a user has logged into the database and doesn't use it for 30 minutes he/she will be automatically logged out. So this is about setting the idle time.

## What is PRIVATE_SGA?
**Ans:**

## What is 'FAILED_LOGIN_ATTEMPTS' in Kernel resources?
<img width="1371" height="840" alt="image" src="https://github.com/user-attachments/assets/81bf3ac7-ac8d-4d02-914f-1d5003444112" />

**Ans:** It makes sure that after a number of failed attempts at password the user is locked out for 24 hours. Here it is 10 times as a DBA we can adjust it.

## What is 'PASSWORD_LIFE_TIME' in Kernel resources?
<img width="1371" height="840" alt="image" src="https://github.com/user-attachments/assets/7d67e5cb-83d8-4fec-89bf-20926e51dc9f" />

**Ans:** It indicates that we have to change our password after 180 days. A similar concept has been seen in Banking app where we have to change our banking password and transaction password after 3 months.

## What is 'PASSWORD_REUSE_TIME' in Kernel resources?
<img width="1370" height="840" alt="image" src="https://github.com/user-attachments/assets/efc4133f-5ae6-4c50-b421-9668f7cc556e" />

**Ans:** This indicates how many times a old password can be used. Sometimes in banking app we can't use old password we have to use new password.

## What is 'PASSWORD_REUSE_MAX' in Kernel resources?
<img width="1374" height="840" alt="image" src="https://github.com/user-attachments/assets/dfe35294-d3c3-4131-8bfb-5e1d689bf71d" />

**Ans:** This indicates how many times a password can be used to maximum. 

## What is 'PASSWORD_LOCK_TIME' in Kernel resources?
<img width="1372" height="840" alt="image" src="https://github.com/user-attachments/assets/9ed6985c-1dd8-4987-adb1-4acf89d02d94" />

**Ans:** It indicates that if a fails to login after repeated entry of wrong password, then we can use it decide how much time should a user be locked out from the system. Right now it is set to 1day or 24 hrs.

## What is 'PASSWORD_VERIFY_FUNCTION' in Kernel resources?
<img width="1371" height="840" alt="image" src="https://github.com/user-attachments/assets/eb961433-8b85-442c-85d9-ec0bb4917fa8" />

**Ans:** We can set conditions of good or strong password like a password should have special character and it should be no less than 8 letters long. These kind of conditions can be set with this resource as a dba.

## What is 'PASSWORD_GRACE_TIME' in Kernel resources?
<img width="1368" height="840" alt="image" src="https://github.com/user-attachments/assets/dd4a7e8d-0f23-4465-bf78-6089c8d45476" />

**Ans:** It  defines a password grace time, suppose a password has been same for 180 days it will give you 7 days of grace time to change your old password to a new one. If you fail to change your password within that time then your system will get locked.

## How to create a profile?
code: 

create profile sales limit
SESSIONS_PER_USER 1
IDLE_TIME 3000
FAILED_LOGIN_ATTEMPTS 2
PASSWORD_LIFE_TIME 90;

<img width="351" height="191" alt="image" src="https://github.com/user-attachments/assets/18b99800-3d28-41fb-a17f-e5bcb9355bcb" />

## How to change a users profile from default?
Step 1: Change the user tom profile from default to sales.

code: alter user tom profile sales;

<img width="351" height="106" alt="image" src="https://github.com/user-attachments/assets/fd71a696-5a7c-432b-b124-fad9d501011e" />


Step 2: Check if the profile is working or not:-

* Check the SESSION_PER_USER limit. Open two terminals and try to login as user tom from both of them. 

<img width="1919" height="355" alt="image" src="https://github.com/user-attachments/assets/4d07a4bd-e358-49fd-9d9f-5743cece2cf0" />

<img width="1924" height="495" alt="image" src="https://github.com/user-attachments/assets/fc238899-866a-43af-89c4-cc71a23570a7" />


* Check the FAILED_LOGIN_ATTEMPTS. Try giving wrong password 2 times and then give the right password and see if the system is locked or not.

<img width="659" height="403" alt="image" src="https://github.com/user-attachments/assets/b230f560-1a60-4057-b069-e01f0a51e167" />


## How to check if a account is locked or not and open it?
Step 1: Connect to sys user and set the columns.

code: col username for a20

code: col default_tablespace for a20

code: col profile for a20

code: col account_status for a20

Step 2: Run the select query for the locked user.

code: select username, default_tablespace, profile, account_status from dba_users where username like 'TOM';

<img width="1002" height="255" alt="image" src="https://github.com/user-attachments/assets/6d3cf49d-510b-4b66-b161-627edf69842a" />


Step 3: Open the locked account.

code: alter user tom account unlock;

<img width="1040" height="230" alt="image" src="https://github.com/user-attachments/assets/bd675eb3-47ae-4fad-b1cc-2295fcf0a12a" />


## How to reset a users password and unlock his account?

code: alter user tom identified by sha_info account unlock;

[Note: Now the new password will be **sha_info** instead of **oracle**.]

<img width="1041" height="262" alt="image" src="https://github.com/user-attachments/assets/a8bca4f2-3da5-4d3f-8893-52f0209317e3" />
