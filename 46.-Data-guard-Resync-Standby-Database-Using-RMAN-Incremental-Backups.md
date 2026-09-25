# Resync Standby Database Using RMAN Incremental Backups

Normally in Data guard setup the archive logs of primary are sent to standby where they are applied. Now some times due to network issue or other factors the logs are not send or are failed to send over, or sometimes the archive logs are deleted from the primary. Now whenever this situation happens, the standby can't sync with the primary.

To solve this issues there are three types of solution:-

1. Restore the missing archive log from a backup onto the primary server. If you are using Standby then it will be able to pick up this log and transfer it to the DR site to apply to the standby database.

2. Rebuild the standby database. With Standby the standby database can be rebuilt using the CSD (create standby database)

3. Resync the standby database using an incremental RMAN backup from the primary database. This does not require a full rebuild of the standby database and is, therefore, considerably more efficient.

Here we will do the third option.

Step 1: Check the SCN number of both primary and standby.

code:
```
select current_scn from v$database;
```

<img width="1917" height="178" alt="image" src="https://github.com/user-attachments/assets/31496bc5-3262-410b-8080-235143759ec3" />


we have primary scn- **2728446**, standby scn- **2725520**.

Step 2: We have to stop the MRP (Managed Recovery Process) in **standby** machine. 

code:
```
alter database recover managed standby database cancel;
```

<img width="646" height="87" alt="image" src="https://github.com/user-attachments/assets/feef6eb9-27ac-42ed-907a-d01dbe0b5730" />

Step 3: Shut down the standby.

code:
```
shu immediate
```

Step 4: Now we go to the primary and take an incremental backup using the scn number **"2791087"** we previously checked in step 1. First we enter into RMAN.

code:
```
rman target /
```

<img width="760" height="187" alt="image" src="https://github.com/user-attachments/assets/1367649d-9969-41c6-923f-072625864964" />

Before running the RUN code shown below, open a new terminal and create a directory named backup in the **'/home/oracle'** location. Use this code.

code:
```
mkdir -p /home/oracle/backup
```

<img width="670" height="273" alt="image" src="https://github.com/user-attachments/assets/21beb761-554e-410a-9b75-43da89a93bf4" />

code:
```
run {
allocate channel c1 type disk format '/home/oracle/backup/rman_bkup%U.rmb';
backup incremental from scn 2791087 database;
}
```

<img width="1062" height="637" alt="image" src="https://github.com/user-attachments/assets/83b7b011-c47c-434f-b3d4-1ef84437196f" />

<img width="785" height="110" alt="image" src="https://github.com/user-attachments/assets/1094b8a9-c7fd-4da5-a310-f1e594960914" />

Step 5: Now go to SQL prompt in primary and create a control file for standby.

code:
```
alter database create standby controlfile as '/home/oracle/control01.ctl';
```

<img width="782" height="141" alt="image" src="https://github.com/user-attachments/assets/1b8a14e1-8ff4-497f-ac79-fcc8bdf6bce3" />

<img width="885" height="120" alt="image" src="https://github.com/user-attachments/assets/fbc770b1-3339-4e29-8e18-194f1d73c06d" />

Step 6: Now we send the RMAN backup file and control file from primary to standby.

For control file code:

```
scp /home/oracle/control01.ctl oracle@192.168.56.18:/home/oracle/
```

<img width="937" height="138" alt="image" src="https://github.com/user-attachments/assets/20d007b1-d4bd-4ed5-8095-d3f069cb1027" />

For backup, first create a backup directory in standby.

code:
```
mkdir -p backup
```

<img width="676" height="310" alt="image" src="https://github.com/user-attachments/assets/e556a2c5-bd70-475e-a000-a37b0521f169" />

Then send the backup generated in primary to the newly created backup directory in standby.

code:
```
scp /home/oracle/backup/rman_bkup0q52va4d_1_1.rmb oracle@192.168.56.18:/home/oracle/backup/
```

code:
```
scp /home/oracle/backup/rman_bkup0r52va4k_1_1.rmb oracle@192.168.56.18:/home/oracle/backup/
```

<img width="1905" height="127" alt="image" src="https://github.com/user-attachments/assets/0d91c642-44d2-4355-8170-63d9644a528c" />

Step 7: Start the standby in no mount state.

code:
```
startup nomount;
```

<img width="473" height="217" alt="image" src="https://github.com/user-attachments/assets/031c1389-9075-4938-8985-1f2b3f5d6c3e" />

Step 8: Now check the control file location of standby database by checking the parameter. Use this command below in SQL prompt.

code:
```
show parameter control_files
```

<img width="761" height="176" alt="image" src="https://github.com/user-attachments/assets/dcb288db-bc70-4917-b4a6-6362b81126c6" />


Step 9: Now first rename the control file that were previously present in the standby and then replace them with the new control file we got from primary.

<img width="807" height="572" alt="image" src="https://github.com/user-attachments/assets/40ba9843-e925-4849-8376-e6784d5521d5" />

code:
```
cp control01.ctl /u01/app/oracle/oradata/PROD/control01.ctl
```

code:
```
cp control01.ctl /u01/app/oracle/fast_recovery_area/PROD/control02.ctl
```

<img width="892" height="492" alt="image" src="https://github.com/user-attachments/assets/ce755212-61fb-445a-a672-a70cc38238b0" />

Step 10: Now take the standby database to mount state.

code:
```
alter database mount standby database;
```

<img width="552" height="127" alt="image" src="https://github.com/user-attachments/assets/eaa28cbe-9384-427c-aa9e-2d72c9f988a8" />


Step 11: Now, in standby, we enter RMAN first, and then we implement the backup we got from primary.

code:
```
rman target /
```

<img width="785" height="198" alt="image" src="https://github.com/user-attachments/assets/a2f39123-b055-40a2-86af-4cb8225f2b85" />


code:
```
catalog start with '/home/oracle/backup';
```

<img width="641" height="316" alt="image" src="https://github.com/user-attachments/assets/babf8d65-9a60-4fb3-843c-5ff4db1eeb10" />

<img width="1015" height="678" alt="image" src="https://github.com/user-attachments/assets/cb66acab-2152-4cf4-a196-bf59000856ad" />


Step 12: Now we stop the MRP process if not stopped already.

code:
```
alter database recover managed standby database cancel;
```

Then we recover database. Remember to enter RMAN prompt again.

code:
```
recover database;
```

<img width="982" height="430" alt="image" src="https://github.com/user-attachments/assets/0520cc19-ec61-4931-82cc-9e2ee8c56f39" />

Step 13: Start the MRP process in standby again.

code:
```
alter database recover managed standby database disconnect from session;
```

<img width="817" height="78" alt="image" src="https://github.com/user-attachments/assets/b82b638f-f85c-46e9-9264-b5013f426e0e" />

Step 14: Now we check the max sequence number of both primary and standby.

code: 
```
SELECT MAX(SEQUENCE#) FROM V$ARCHIVED_LOG;
```

<img width="1917" height="160" alt="image" src="https://github.com/user-attachments/assets/4e357da2-c3a9-4bf1-aec6-b0c66366f642" />


## Simplified Standby Resynchronization (Oracle 12c / 18c / 19c+)

Starting from Oracle 12c (and refined in 18c/19c), you can skip traditional manual recovery workflows—such as creating standby control files on the primary, taking manual incremental RMAN backups, and transferring files via `scp`. 

RMAN streams missing datafile blocks and updates standby metadata automatically over the network using a single command.

---

### Prerequisites
1. **TNS Alias:** The standby server `tnsnames.ora` file must have a service alias pointing directly to the primary database.
2. **Database State:** The standby database must be in **`MOUNT`** mode.
3. **MRP Disabled:** Managed Recovery must be canceled first (`ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;`) to prevent `RMAN-05150` errors.

---

### Command Syntax

Connect to RMAN locally on the Standby database:

```bash
rman target /
```

Run direct network recovery:

```
RECOVER STANDBY DATABASE FROM SERVICE primary_tns;
```

Important Notes & Syntax RulesCompression Syntax: If appending network compression to save bandwidth, use the keyword BACKUPSET:   

* Compression Syntax: If appending network compression to save bandwidth, use the keyword BACKUPSET:   

```
RECOVER STANDBY DATABASE FROM SERVICE primary_tns USING COMPRESSED BACKUPSET;
```

* Avoid BACKUP Typo: Using USING COMPRESSED BACKUP causes a syntax error (RMAN-01007: syntax error: found "backup": expecting one of: "backupset").   

* Licensing Requirement: The USING COMPRESSED BACKUPSET clause requires the Oracle Advanced Compression Option. If this option is not licensed, run the command without it to avoid RMAN-05145: incompatible option [cite: 6].