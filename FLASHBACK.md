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

Step 1: 