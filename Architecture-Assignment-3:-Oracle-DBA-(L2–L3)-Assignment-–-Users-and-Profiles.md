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

## Unlock a locked user account and reset the password.

## Identify all users whose passwords will expire within the next 15 days.

## Find all locked accounts in the database.

## Identify users assigned to the DEFAULT profile.
