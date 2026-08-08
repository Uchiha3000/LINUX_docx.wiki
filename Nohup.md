# RMAN Nohup

Step 1: Go to u02 file location and create a **.cmd** file and **.sh** file.

code:
```
cd /u02
```

code:
```
vi full_backup.cmd
```

code:
```
run
{
backup full database plus archivelog;
}

```

code:
```
vi full_backup.sh
```

code:
```
export ORACle_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export ORACLE_SID=prod
export PATH=$PATH:$ORACLE_HOME/bin 
rman target / msglog /u02/full_backup.log cmdfile=/u02/full_backup.cmd

```

<img width="711" height="277" alt="image" src="https://github.com/user-attachments/assets/df4f29d3-d0fd-41e4-b96c-40d6839749db" />

This msglog **"/u02/full_backup.log"** means that backup log is created in u02 location with the name **"full_backup.log"**.

Step 2: Change the mode of u02 directory.

code:
```
chmod -R 775 /u02
```

<img width="619" height="150" alt="image" src="https://github.com/user-attachments/assets/0513d8c7-561b-4d81-a086-62951e30b997" />

Step 3: Now lets start our rman nohup.

code:
```
nohup ./full_backup.sh &
```

Step 4: Now lets check our cmd, sh and log file in u02 location.

code:
```
ll
```

<img width="801" height="273" alt="image" src="https://github.com/user-attachments/assets/d7216fa9-0273-4ac6-8ef3-c1ed0d7b42bb" />

Step 5: Check the backup in rman.

code:`rman target /`

code:
```
list backup;
```
<img width="1108" height="637" alt="image" src="https://github.com/user-attachments/assets/9eb8831a-dc52-4d45-8bfb-8e373abff820" />

<img width="1360" height="910" alt="image" src="https://github.com/user-attachments/assets/d58976c1-475a-4f26-af6d-115bfe7d7686" />


# EXPDP Nohup

Step 1: Go to the u02 file location and create a **.par** file and **.sh** file.

code:
```
cd /u02
```

code:
```
vi expdp.par
```

code:
```
DIRECTORY=expbackup
DUMPFILE=full_prod.dmp
LOGFILE=prod_full.log
FULL=y
```

code:
```
vi expdp.sh
```

code:
```
export  ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export ORACLE_SID=prod
export PATH=$PATH:$ORACLE_HOME/bin 
expdp hr/oracle parfile=/u02/expdp.par
```

<img width="574" height="253" alt="image" src="https://github.com/user-attachments/assets/a3f614a5-ccf6-491d-a60b-eabccf1368ef" />

Step 2: Enter SQL prompt and give hr user permissions it needs. Also remember to create a logical directory for the physical directory of expbackup.

code:
```
create directory expbackup as '/u02/expbackup';
```

(Although the logical directory was already created in in RMAN Nohup, so you don't need to recreate it.)

code:
```
grant exp_full_database to hr;
```

<img width="341" height="72" alt="image" src="https://github.com/user-attachments/assets/db94543b-7672-478c-b6c6-a47391ad3b56" />

code:
```
grant read,write on directory expbackup to hr;
```

<img width="470" height="134" alt="image" src="https://github.com/user-attachments/assets/b7ed80f0-a6cf-4656-af36-46e66a234418" />


Step 3: Change the mode of u02 directory.

code:
```
chmod -R 775 /u02
```

Step 4: Now lets start the nohup expdp.

code:
```
nohup ./expdp.sh &
```

<img width="525" height="59" alt="image" src="https://github.com/user-attachments/assets/76e7cd92-0d93-42f0-9a92-1b897ff4e94d" />

Step 5: Now new dmp and log file are created.

code:
```
cd /u02/expbackup
```

<img width="634" height="165" alt="image" src="https://github.com/user-attachments/assets/dfb12fe5-7bad-4645-b521-666d62d92e2e" />

Step 6: Now if your expdp is successfull then this message will be saved in nohup.out

code:
```
cat nohup.out
```

<img width="350" height="18" alt="image" src="https://github.com/user-attachments/assets/1fd80def-fb0b-4ddd-8e0b-1632438cf6f3" />

<img width="883" height="809" alt="image" src="https://github.com/user-attachments/assets/44f0c0a9-ee45-4ab7-8d0a-9920ea351f8d" />

<img width="946" height="283" alt="image" src="https://github.com/user-attachments/assets/f57e4b85-12b5-4c23-9788-77d43c82abd3" />
