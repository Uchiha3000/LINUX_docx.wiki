# AUDITING

## What is Auditing?

**Ans:** Auditing is the process of recording and monitoring activities performed by users in an Oracle database, such as logins, logouts, data changes, and administrative actions.

## How to engage Auditing?

**Step 1:** Set the environment, and startup the database.

Step 2: Check the audit trail using the command below.

code:
```
show parameter audit;
```

See that the audit trail is DB only, so we make it to **DB, EXTENDED**. It is necessary because DB means Oracle stores the audit records inside the database, primarily in the audit trail views/tables. While EXTENDED means Oracle stores additional information about the audited SQL statement, such as **SQL text** and **Bind variable information**.

Step 3: To change audit trails DB to DB, EXTENDED do the code given below.

code:
```
alter system set audit_trail= DB, EXTENDED scope=spfile;
```

Step 4: Now to make the changes take effect we restart or bounce the DB.

code:`shu immediate`

code:`startup`


Now check again.

code:
```
show parameter audit;
```

<img width="928" height="309" alt="image" src="https://github.com/user-attachments/assets/bd886441-5ada-452c-b0cd-ec3f1b1a7c46" />

Step 5: Now we set audit on tables and select, insert delete and update operations on scott users emp table. Also we will set audit on poco user.

code:
```
audit table;
```

code:
```
audit select,insert,update,delete on scott.emp by access;
```

<img width="816" height="204" alt="image" src="https://github.com/user-attachments/assets/949f6c97-9f0d-428e-9283-724b19c7d2df" />

code:
```
audit session by poco;
```

<img width="338" height="124" alt="image" src="https://github.com/user-attachments/assets/1fc583d8-d89c-4836-a0f9-1d2e79588ad7" />

Step 6: Give permission to poco user.

code:`conn / as sysdba`

code:
``` 
grant select, insert, update, delete on scott.emp to poco;
```

<img width="611" height="94" alt="image" src="https://github.com/user-attachments/assets/dab997f4-cd0f-49e9-be79-248ba2557aa7" />

Step 7: Now lets perform these operations in poco user, so that we can later check if they show in audit query.

code:
```
conn poco/oracle
```

code:
```
select * from scott.emp;
```

<img width="760" height="397" alt="image" src="https://github.com/user-attachments/assets/3a287aa1-f895-4595-9618-7d5a063dfff9" />

code:
```
update scott.emp set ENAME='ALLEN1' where EMPNO=7499;
```

<img width="625" height="137" alt="image" src="https://github.com/user-attachments/assets/d0bb8892-5b2f-4af8-a02f-315143617d1a" />

code:
```
delete scott.emp where ENAME='FORD';
```
<img width="428" height="113" alt="image" src="https://github.com/user-attachments/assets/2c0d8e66-1b2f-483c-a5a7-c97adc000e1e" />

Step 8: Now lets check the audit trail.

code:`conn / as sysdba`

code:
```
col os_username for a20
col username for a20
col SQL_TEXT for a60
set line 200 pages 200
```

<img width="305" height="139" alt="image" src="https://github.com/user-attachments/assets/c9da26ec-aebf-443b-b72b-c62490b02f3d" />

Checking all audit trails.

code:
```
select os_username,username,SESSIONID,TIMESTAMP,SCN,SQL_TEXT from dba_audit_trail;
```

<img width="1276" height="298" alt="image" src="https://github.com/user-attachments/assets/7abcbaa3-2df8-4e84-9cb7-c05c6bae2a2b" />


Now let's check the sessions (i.e. how many time poco user was login and logoffed) of poco user arranged according to their timestamp.

code:
```
SELECT username,returncode,ACTION_NAME,TO_CHAR(timestamp, 'DD-MON-YYYY HH24:MI:SS') AS login_time from dba_audit_session where username = 'POCO' ORDER BY timestamp;
```

<img width="1536" height="148" alt="image" src="https://github.com/user-attachments/assets/cde57cdf-e56c-4796-aec5-0b8379c53aef" />
