# Section A: User Administration

## Create a database user APP_USER with:-

**1. Default Tablespace USERS**

**2. Temporary Tablespace: TEMP**

**3. Quota: 200 MB on USERS tablespace**

code:
```
create user APP_USER identified by oracle default tablespace USERS temporary tablespace TEMP quota 200M on USERS;
```

<img width="1102" height="76" alt="image" src="https://github.com/user-attachments/assets/9af9e503-a77f-4317-9cd9-1430e0cf0c53" />

## Grant the following privileges to APP_USER:

**1. CREATE SESSION**

code:
```
grant create session to APP_USER;
```

<img width="437" height="77" alt="image" src="https://github.com/user-attachments/assets/4d5a820a-cf2e-4815-adec-c2fb9634ae89" />

**2. CREATE TABLE**

code:
```
grant create table to APP_USER;
```

<img width="396" height="72" alt="image" src="https://github.com/user-attachments/assets/ae0c2588-93ec-41a5-b89a-4f23c1496f58" />


**3. CREATE VIEW**

code:
```
grant create view to APP_USER;
```

<img width="401" height="72" alt="image" src="https://github.com/user-attachments/assets/c900895f-f421-46ed-8362-3d051c3a439c" />


**4. CREATE SEQUENCE**

code:
```
grant create sequence to APP_USER;
```

<img width="407" height="77" alt="image" src="https://github.com/user-attachments/assets/8bfa473c-2f87-4416-8100-b1af9c343089" />


## Verify all privileges assigned to APP_USER.

code: 
```
select grantee, privilege from dba_sys_privs where grantee like 'APP_USER';
```

<img width="791" height="406" alt="image" src="https://github.com/user-attachments/assets/554f043e-a2e6-4013-81bb-2affad305951" />

## Create a role named APP_DEVELOPER_ROLE and assign appropriate privileges for an application developer.

code: 
```
grant create session, create table, create view, create sequence, create synonym to APP_DEVELOPER_ROLE;
```

<img width="996" height="70" alt="image" src="https://github.com/user-attachments/assets/03e3ef61-3abc-4b55-9d32-857efaa3ccc1" />


## Grant the role APP_DEVELOPER_ROLE to APP_USER.

code:
```
grant APP_DEVELOPER_ROLE to APP_USER;
```

<img width="497" height="101" alt="image" src="https://github.com/user-attachments/assets/eaa87a76-e6d3-4f63-9716-f729aae95043" />


## Verify role assignments for APP_USER.

code:
```
select grantee, granted_role from dba_role_privs where grantee like 'APP_USER';
```

<img width="827" height="150" alt="image" src="https://github.com/user-attachments/assets/f265983c-13ba-42bb-87df-f921e1f724c8" />

# Section B: Profile Management

## Create a profile named APP_SEC_PROFILE with the following requirements:

**1. Maximum 2 concurrent sessions per user**

**2. Account locked after 3 failed login attempts**

**3. Password expiry after 60 days**

**4. Password reuse restricted for 365 days**

**5. Account unlock after 1 hour**

**6. Maximum connect time of 120 minutes**

**7. Idle session timeout of 30 minutes**

code:
```
create profile	APP_SEC_PROFILE limit SESSIONS_PER_USER 2 FAILED_LOGIN_ATTEMPTS 3 PASSWORD_LIFE_TIME 60 PASSWORD_REUSE_TIME 365 PASSWORD_LOCK_TIME 1/24 CONNECT_TIME 120 IDLE_TIME 30
```

<img width="1732" height="148" alt="image" src="https://github.com/user-attachments/assets/d63de076-b343-49d4-b3e1-f67ccbcd789f" />


## Assign APP_SEC_PROFILE to APP_USER.

code: 
```
alter user APP_USER profile APP_SEC_PROFILE;
```


## Verify the profile assignment.

code:
```
select username, profile from dba_users where username like 'APP_USER';
```

<img width="797" height="147" alt="image" src="https://github.com/user-attachments/assets/6ea5137d-3992-4d3c-85d8-8b5aaace9175" />


## Generate a report showing all profile resource limits configured in the database.

code:
```
select profile, resource_name, resource_type, limit from dba_profiles where profile like 'APP_SEC_PROFILE';
```

<img width="1058" height="757" alt="image" src="https://github.com/user-attachments/assets/362b6841-5b6d-4db5-824c-c567aa4aaef2" />


# Section C: Password and Account Management

## Force password expiration for APP_USER.

code: 
```
alter user APP_USER password expire;
```

<img width="468" height="287" alt="image" src="https://github.com/user-attachments/assets/1c76d3c9-f1d3-4500-9ed7-2ce855a657e8" />

## Unlock a locked user account and reset the password.

code: alter user APP_USER identified by oracle1 account unlock;

<img width="647" height="101" alt="image" src="https://github.com/user-attachments/assets/46f37e17-c126-4e90-86d5-88fa6ff8eebd" />

## Identify all users whose passwords will expire within the next 15 days.

code: 
```
select username, profile, expiry_date from dba_users where expiry_date between sysdate and sysdate + 15 order by expiry_date;
```

<img width="1181" height="117" alt="image" src="https://github.com/user-attachments/assets/c0758171-62a8-40ad-8e63-56bcea61970f" />


## Find all locked accounts in the database.

code:
```
select username, user_id, account_status from dba_users where account_status like 'LOCKED';
```

<img width="1031" height="613" alt="image" src="https://github.com/user-attachments/assets/7f6bb626-be4f-4544-b652-f9d5a4f5988b" />
<img width="592" height="331" alt="image" src="https://github.com/user-attachments/assets/3df7f8f5-a39b-4f81-bc1e-517f1b348263" />

## Identify users assigned to the DEFAULT profile.

code:
```
select username, profile from dba_users where profile like 'DEFAULT';
```

<img width="712" height="780" alt="image" src="https://github.com/user-attachments/assets/0f61ae51-3e20-4bed-9ed2-6eb08cfb4020" />
<img width="371" height="247" alt="image" src="https://github.com/user-attachments/assets/91a1cbbe-4941-4f32-8216-4a203152c80b" />

# Section D: Monitoring and Reporting

## Generate a report containing:

* **Username**

* **Profile Name**

* **Account Status**

* **Created Date**

* **Expiry Date**

* **Lock Date**

code:
```
select USERNAME, PROFILE, ACCOUNT_STATUS, CREATED, EXPIRY_DATE, LOCK_DATE from dba_users order by username;
```
<img width="1165" height="785" alt="image" src="https://github.com/user-attachments/assets/794c7b88-4a9d-46f5-80b0-5664839d3243" />

<img width="1140" height="265" alt="image" src="https://github.com/user-attachments/assets/76485666-7161-4021-8a17-bd6dede9a3a3" />

## Generate a report showing:

**1. Username**

**2. Profile**

**3. Sessions Per User Limit**

**4. Failed Login Attempts**

**5. Password Life Time**

## List all users with administrative privileges.

code:
```
select grantee, granted_role from dba_role_privs where granted_role like 'DBA';
```

<img width="840" height="161" alt="image" src="https://github.com/user-attachments/assets/f2117242-5336-45a3-a8e1-d761a274ab55" />



## Identify users who have unlimited tablespace quota.

## Generate a report of users who have not logged in during the last 90 days.

# Section E: Troubleshooting Scenarios

## A user receives:

ORA-28000: The account is locked
Explain the investigation and resolution steps.

## A user receives:

ORA-02391: exceeded simultaneous SESSIONS_PER_USER limit
Explain how to identify active sessions and resolve the issue.

## A user receives:

ORA-01045: user lacks CREATE SESSION privilege
