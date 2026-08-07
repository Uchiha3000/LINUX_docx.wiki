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
