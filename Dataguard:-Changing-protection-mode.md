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

Step 2: 