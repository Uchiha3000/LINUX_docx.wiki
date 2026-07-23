# FLASHBACK

## What is Flashback?

**Ans:** It is an oracle feature, that helps us to go to a previous state of data or database. It does that with the help of flashback logs and restore point.

## What are the types of Flashback?

**Ans:** There are three types of flashback:-

1. Transactional level Flashback
2. Database level Flashback
3. Table level Flashback

## How to turn on flash back?

Step 1: Take the Db to mount state.

code:
```
startup mount
```

Step 2: Turn on flash back mode.

code:
```
alter database flashback on;
```

Step 3: Now take the database to open mode.

code:
```
alter database open;
```

Step 4: Check if flashback is turned on or not.

code:
```
select flashback_on from v$database;
```

<img width="877" height="1041" alt="image" src="https://github.com/user-attachments/assets/e15b292c-c6e2-407d-810f-94486dd06721" />

## Show table-level flashback

Step 1: Create a user scott and give it the required permissions. Since if we drop a table as sys user it gets deleted permanently and there is no chance to flashback it back from recyclebin.

code:
```
create user scott identified by oracle quota 20M on users;
```

code:
```
grant create session to scott;
```

code:
```
grant create table to scott;
```

<img width="582" height="70" alt="image" src="https://github.com/user-attachments/assets/2ae057b5-b678-4253-a4e5-c2083dc37e61" />

<img width="382" height="72" alt="image" src="https://github.com/user-attachments/assets/a2e90764-9846-4ea8-ab4d-b1e80b6695c0" />

<img width="345" height="70" alt="image" src="https://github.com/user-attachments/assets/82c56442-bb4c-4c65-af5e-c3049c9b7341" />

Step 2: Now login to scott user and create table named emp.

code:
```
conn scott/oracle
```

code:
```
create table emp(empno number(6), ename varchar2(10), job varchar2(10), sal number(8,2));
```

Insert records

code:
```
INSERT INTO emp (empno, ename, job, sal)
SELECT LEVEL,
       'EMP' || LEVEL,
       'CLERK',
       25000
FROM dual
CONNECT BY LEVEL <= 10;
```

<img width="885" height="286" alt="image" src="https://github.com/user-attachments/assets/e2ec11b0-30b7-4ff6-958a-958234934911" />

Step 3: Now create a second table as emp_c it will be a duplicate of emp we will create and drop it, so that we can use table level flashback to bring it back.

code:
```
create table emp_c as select * from emp;
```

code:
```
drop table emp_c;
```

<img width="617" height="567" alt="image" src="https://github.com/user-attachments/assets/fe2974fd-4640-4131-81b2-ad44d751d20d" />

Step 4: Let's check recycle bin for the table.

code:
```
show recyclebin;
```

<img width="770" height="106" alt="image" src="https://github.com/user-attachments/assets/dc827046-ef56-41e2-8178-22018c2d5417" />

See the table object in the recycle bin named as **"BIN$VzSwETv5FeLgYwEAAH+00Q=="**, it is the deleted table emp_c.

Step 5: Now we will use it to do table level flashback and bring back emp_c table.

code:
```
flashback table "BIN$VzSwETv5FeLgYwEAAH+00Q==$0" to before drop;
```

<img width="700" height="72" alt="image" src="https://github.com/user-attachments/assets/a648c306-651e-4da5-8745-ab0bf676fb3d" />

Step 6: Now lets check if the table has comeback or not.

code:
```
select * from emp_c;
```

code:
```
select * from tab;
```

<img width="885" height="684" alt="image" src="https://github.com/user-attachments/assets/4c5626b4-3644-4089-8fa2-8a046feb5a68" />

<img width="472" height="168" alt="image" src="https://github.com/user-attachments/assets/1b33c68e-aa0d-46be-8392-7fc94d501527" />


See, after the flashback, the table emp_c has come back.

## Show Database level flashback

To show database level flashback we are gonna create a restore point and create a user after that and then we are gonna take the database to the restore point and check that the user is gone now.

Step 1: Check the number of users in the prod database.

code:
```
select count(*) from dba_users;
```

<img width="395" height="105" alt="image" src="https://github.com/user-attachments/assets/0a8c0ec9-a91b-4e99-b5a5-c8a72eb61284" />

Step 2: Now let's create a restore point named Thur07_26.

code:
```
create restore point Thur07_26;
```

<img width="372" height="77" alt="image" src="https://github.com/user-attachments/assets/70623efe-a21b-4e8e-8d00-547d50a96318" />

Step 3: Now lets create a user and check the number of users again.

code:
```
create user Aman identified by oracle;
```

code:
```
select count(*) from dba_users;
```

<img width="393" height="75" alt="image" src="https://github.com/user-attachments/assets/73d14537-0e70-4967-ae46-085bc05e21f9" />

<img width="395" height="108" alt="image" src="https://github.com/user-attachments/assets/71abbd0b-e9ea-4537-b2c3-a3f65d0942fd" />

Step 4: Shutdown and restart the database in mount state again.

code:
```
shu immediate
```

code:
```
startup mount
```

<img width="497" height="268" alt="image" src="https://github.com/user-attachments/assets/323cef33-a59a-4fff-9022-ffe50004c262" />

Step 5: Let's check our restore point.

code:
```
desc v$restore_point;
```

<img width="755" height="298" alt="image" src="https://github.com/user-attachments/assets/18b2a8a1-7d87-448a-a9ba-c876cb194845" />

code:
```
select NAME, SCN, TIME from v$restore_point;
```

<img width="657" height="220" alt="image" src="https://github.com/user-attachments/assets/1610fa2e-129a-47bf-bfd9-ce28537bfe96" />

Step 6: Now we use flashback to restore the database to the restore point.

code:
```
flashback database to restore point THUR07_26;
```

<img width="615" height="70" alt="image" src="https://github.com/user-attachments/assets/60ebf090-b23a-498c-9cdc-dd8513cec25d" />

Step 8: Now we open the database with resetlogs.

code:
```
alter database open resetlogs;
```

<img width="391" height="75" alt="image" src="https://github.com/user-attachments/assets/e03ab383-c695-44ca-9917-f4c95de5add0" />

Step 9: Let's check the number of users.

code:
```
select count(*) from dba_users;
```
<img width="352" height="103" alt="image" src="https://github.com/user-attachments/assets/ecbf5dcb-a100-46ef-8258-4a778ba7d0b8" />

See the number of users have come down to 45 again.

## Show transactional-level flashback

At this level of flashback, we can only view or create tables; we can't take the database or table back to the restore point.

Step 1: We will create and check the emp table.

code:
```
select * from emp;
```

<img width="602" height="310" alt="image" src="https://github.com/user-attachments/assets/d4b3f6de-1f5e-4bad-b00a-8f1aaeb9d71e" />

Step 2: Now we will check  our sysdate and time from dual. But first set the columns.

code:
```
col CURRENT_TIMESTAMP for a40
```

code:
```
select sysdate, current_timestamp from dual;
```

<img width="485" height="145" alt="image" src="https://github.com/user-attachments/assets/e34765a0-c249-430c-8022-728692bce93e" />

Step 3: Now let's update and commit the emp tables salary to 2000 and check the emp table now.

code:
```
update emp set sal=20000;
```

code:
```
commit;
```

code:
```
select * from emp
```

<img width="448" height="130" alt="image" src="https://github.com/user-attachments/assets/0ac34edd-0e06-427b-a11e-f30c7dd52a42" />

<img width="492" height="302" alt="image" src="https://github.com/user-attachments/assets/07d584e4-fc56-45de-ab9d-420fad16cbc0" />

Step 4: Now let's check how the emp table looked like on **"23-JUL-26 12.07.52"**.

code:
```
select * from emp as of timestamp to_timestamp('23-JUL-26 12.07.52','DD-MON-YY HH24:MI:SS');
```

<img width="887" height="315" alt="image" src="https://github.com/user-attachments/assets/febbf3b3-09f5-4c9b-a1aa-aede1733bf54" />

Step 5: Now let's create a table called emp_v using the emp table from **"23-JUL-26 12.07.52"**.

code:
```
create table emp_v as select * from emp as of timestamp to_timestamp('23-JUL-26 12.07.52','DD-MON-YY HH24:MI:SS');
```

code:
```
select * from emp_v;
```

<img width="1111" height="380" alt="image" src="https://github.com/user-attachments/assets/4453c80c-8637-4c2d-a86f-ddf6b94c479d" />
