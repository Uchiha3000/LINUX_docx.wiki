# Dataguard: Changing protection mode from MAXIMUM PERFORMANCE to MAXIMUM AVAILABILITY

Step 1: Do this command to primary and standby.

Primary:
```
ALTER SYSTEM SET LOG_ARCHIVE_DEST_2='SERVICE=prods AFFIRM SYNC VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=prods';
```

Standby:
```
ALTER SYSTEM SET LOG_ARCHIVE_DEST_2=' ';
```

<img width="1227" height="75" alt="image" src="https://github.com/user-attachments/assets/1d1de975-dbe7-4883-a4b8-9f38fbf0623b" />

<img width="407" height="96" alt="image" src="https://github.com/user-attachments/assets/a86b26a6-a6cb-4ee6-985e-ec8c2d20216d" />

Step 2: Shutdown both machines and start them in mount state.

code:``shu immediate``

code:``startup mount``

<img width="602" height="295" alt="image" src="https://github.com/user-attachments/assets/ba02fb9c-1b58-4510-9a5c-21a0e002bf65" />

Step 3: Now we change the protection mode from MAXIMUM PERFORMANCE to MAXIMUM AVAILABILITY.

code:
```
ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE AVAILABILITY;
```

<img width="1655" height="91" alt="image" src="https://github.com/user-attachments/assets/5f2e7a58-b496-4b7a-8d8d-4240793a6949" />

Step 4: Now open the database again for both machines.

code:
```
alter database open;
```

Step 5: Now we check the protection mode for both primary and standby.

code:
```
select protection_mode from v$database;
```

<img width="1917" height="138" alt="image" src="https://github.com/user-attachments/assets/7004780d-1981-4fcb-89dd-765ace0dc953" />

Step 6: Now we check the maximum sequence number of both primary and standby.

code:
```
select thread#,max(sequence#) from v$archived_log group by thread#;
```

