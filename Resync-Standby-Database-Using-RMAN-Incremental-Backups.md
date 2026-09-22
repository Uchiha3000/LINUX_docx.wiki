# Resync Standby Database Using RMAN Incremental Backups

Normally in Data guard setup the archive logs of primary are sent to standby where they are applied. Now some times due to network issue or other factors the logs are not send or are failed to send over, or sometimes the archive logs are deleted from the primary. Now whenever this situation happens, the standby can't sync with the primary.

To solve this issues there are three types of solution:-

1. Restore the missing archive log from a backup onto the primary server. If you are using Standby then it will be able to pick up this log and transfer it to the DR site to apply to the standby database.

2. Rebuild the standby database. With Standby the standby database can be rebuilt using the CSD (create standby database)

3. Resync the standby database using an incremental RMAN backup from the primary database. This does not require a full rebuild of the standby database and is, therefore, considerably more efficient.

Here we will do the third option.

Step 1: Check the max sequence number and SCN number of both primary and standby.

code: 
```
SELECT MAX(SEQUENCE#) FROM V$ARCHIVED_LOG;
```

code:
```
select current_scn from v$database;
```

we have primary scn- , standby scn- .

Step 2: We have to stop the MRP (Managed Recovery Process) in **standby** machine. 

code:
```
alter database recover managed standby database cancel;
```

Step 3: Shutdown the standby.

code:
```
shu immediate
```

Step 4: Now we go to the primary and take an incremental backup using the scn number **""** we previously checked in step 1. First we enter into RMAN.

code:
```
rman target /
```

Before running the RUN code shown below, open a new terminal and create a directory named backup in the **'/home/oracle'** location. Use this code.

code:
```
mkdir -p /home/oracle/backup
```

code:
```
run {
allocate channel c1 type disk format '/home/oracle/backup/rman_bkup%U.rmb';
backup incremental from scn 2791087 database;
}
```

Step 5: Now go to SQL prompt in primary and create a control file for standby.

code:
```
alter database create standby controlfile as '/home/oracle/control01.ctl';
```

Step 6: Now we send the RMAN backup file and control file from primary to standby.

Step 7: Start the standby in no mount state.

code:
```
startup nomount;
```

Step 8: Now check the control file location of standby database by checking the parameter. Use this command below in SQL prompt.

code:
```
show parameter control_files
```

Step 9: Now first rename the control file that were previously present in the standby and then replace them with the new control file we got from primary.


Step 10: Now take the standby database to mount state.

code:
```
alter database mount standby database;
```

Step 11: Now, in standby we enter RMAN first, and then we implement the backup we got from primary.

code:
```
rman target /
```

code:
```
catalog start with '/home/oracle/backup';
```

Step 12: Now we stop the MRP process if not stopped already.

code:
```
alter database recover managed standby database cancel;
```

Then we recover database.

code:
```
recover database;
```

Step 13: Start the MRP process in standby again.

code:
```
alter database recover managed standby database disconnect from session;
```

Step 14: Now we check the max sequence number of both primary and standby.

code: 
```
SELECT MAX(SEQUENCE#) FROM V$ARCHIVED_LOG;
```