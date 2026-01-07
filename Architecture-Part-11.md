# Architecture Part 11

## Create a new user and grant that user all the privilege and roles that Hr user has?
**Step 1: Create a new user.**

code: create user john identified by oracle quota unlimited on users;

<img width="662" height="76" alt="image" src="https://github.com/user-attachments/assets/9df08c9d-23de-4e04-b03a-c9f818310809" />

**Step 2: Check all the system privilege, object privilege and roles that Hr user has.**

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

Step 3: Create a script file

(In dollar prompt) code: vi jprivs.sql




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

[Note: mainly there are two types of resources kernel and password.]
