# Resync Standby Database Using RMAN Incremental Backups

Normally in Data guard setup the archive logs of primary are sent to standby where they are applied. Now some times due to network issue or other factors the logs are not send or are failed to send over, or sometimes the archive logs are deleted from the primary. Now whenever this situation happens, the standby can't sync with the primary.

To solve this issues there are three types of solution:-

1. Restore the missing archive log from a backup onto the primary server. If you are using Standby then it will be able to pick up this log and transfer it to the DR site to apply to the standby database.

2. Rebuild the standby database. With Standby the standby database can be rebuilt using the CSD (create standby database)

3. Resync the standby database using an incremental RMAN backup from the primary database. This does not require a full rebuild of the standby database and is, therefore, considerably more efficient.

Here we will do the third option.

Step 1: Check the max sequence number of both primary and standby along with SCN number.

code: 
```
SELECT MAX(SEQUENCE#) FROM V$ARCHIVED_LOG;
```

Step 2: 