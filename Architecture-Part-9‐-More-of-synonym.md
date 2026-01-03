# Architecture Part 9

## Q. What is the difference between public and private synonym?
Ans: 

**Public Synonym:** A public synonym can be used by any user.

**Private Synonym:** If we create any synonym by default it becomes private synonym. A private synonym can only be used by its creator user, no other user can use it.

## How to check out all privilege of Dhanraj user?
**Ans:** Follow the given code steps in SQL prompt:-

code: desc dba_tab_privs

<img width="755" height="257" alt="image" src="https://github.com/user-attachments/assets/808b23f2-9c40-45bb-9a38-cbc91fa9c248" />

code: col grantee for a20

code: col owner for a20

code: col table_name for a20

code: col privilege for a20\

code: select grantee, owner, table_name, grantor, privilege from dba_tab_privs where grantee like 'DHANRAJ';

<img width="267" height="57" alt="image" src="https://github.com/user-attachments/assets/d5e6befe-4217-4e1b-8a65-a8bc8c297e06" />

<img width="403" height="55" alt="image" src="https://github.com/user-attachments/assets/580b369f-5a76-43fc-8eac-34b0330b9848" />

<img width="1018" height="174" alt="image" src="https://github.com/user-attachments/assets/ebbbabda-2ae9-4ef0-a35b-16257336b7f4" />

## How to revoke privilege of Dhanraj user?
code: revoke select, insert, update on hr.employees from dhanraj;

<img width="605" height="109" alt="image" src="https://github.com/user-attachments/assets/69b7ab3a-79cf-4752-b4bf-1b3bbdb65847" />

## How to check all synonyms?
Ans: Makesure you are logged in a s sys user if not connect it and follow the code steps:-

code: conn / as sysdba

code: desc dba_synonyms

code: col synonym_name for a12

code: col table_owner for a12

code: select owner, synonym_name, table_owner, table_name from dba_synonyms where owner like 'HR' and table_name like 'EMPLOYEES';

<img width="1332" height="258" alt="image" src="https://github.com/user-attachments/assets/069add0c-f01c-484b-867b-53325447820f" />

<img width="1030" height="145" alt="image" src="https://github.com/user-attachments/assets/cf770915-5cd6-495a-b5c2-981e7f9caf95" />

## How to create a public synonym?
code: conn / as sysdba

code: desc t1

code: grant select, insert on dht1 to dhanraj;

code: conn dhanraj/oracle

code: select * from t1;

code: create public synonym dht1 for dhanraj.t1;

<img width="500" height="76" alt="image" src="https://github.com/user-attachments/assets/3be47e63-9526-442a-9223-ac75c6ac5ccc" />

## How to give permission to create user to Dhanraj and make it so that Dhanraj can also give this permission?

code: conn / as sysdba

code: grant create user to dhanraj with admin option;

code: conn dhanraj/oracle

code: create user akash identified by oracle;

["identified by oracle" it means that akash user password is oracle]

code: grant create session to akash;

code: grant create user to akash;

<img width="670" height="383" alt="image" src="https://github.com/user-attachments/assets/df9b9373-d975-4c20-8dde-1366a56bda7a" />
