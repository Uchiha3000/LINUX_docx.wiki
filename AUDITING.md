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