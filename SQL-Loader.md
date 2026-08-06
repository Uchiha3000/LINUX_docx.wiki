# SQL Loader

SQL*Loader (SQLLDR) is an Oracle utility used to load data from external files, such as CSV, TXT, or DAT files, into Oracle database tables quickly and efficiently.

## How to use SQL loader to import a table from excel sheet to the database, creating a table?

Step 1: Create a table in Excel sheet.

<img width="618" height="619" alt="image" src="https://github.com/user-attachments/assets/899490fc-8ef1-423e-84b6-7df23ae9bd4b" />

Also make sure your last column is a made with letter. Also save the excel sheet in the shared folder location and in **.csv** format.

<img width="1268" height="806" alt="image" src="https://github.com/user-attachments/assets/7fa5736a-baa5-4d92-a97c-170ed29fa0ab" />

Step 2: Create a user and in it create a table, keep in mind that the columns name and data type should be the same as excel sheets table.

code:
```
create table jobs     
    (
    name varchar2(10),  
    job varchar2(10),
    salary number(8),
    location varchar2(10)
    );

```

<img width="268" height="84" alt="image" src="https://github.com/user-attachments/assets/1bb75743-b1b6-4113-9394-904ef828a9da" />
<img width="476" height="244" alt="image" src="https://github.com/user-attachments/assets/fb10584c-b057-491b-9df0-8bb96b4e4bf7" />

Step 3: Now check the created table structure.

code:``desc jobs``

<img width="920" height="349" alt="image" src="https://github.com/user-attachments/assets/dc5d7190-c54e-4b47-9ae7-d1e30398ef63" />

Step 4: Now we need to keep the csv file in a directory and make a control file in that location. So let's go to root user in a new terminal.

code:`su - root`

code: `mkdir -p /u02/sqlloader`

<img width="796" height="175" alt="image" src="https://github.com/user-attachments/assets/11d1d4d9-af04-4797-99af-4f0ed2943e48" />

Now lets copy the csv excel file to the location "/u02/sqlloader"

code:
```
cp /media/sf_Software/Book1.csv /u02/sqlloader/Book1.csv
```

<img width="772" height="149" alt="image" src="https://github.com/user-attachments/assets/ebf4b632-2c2f-40cb-bcd2-a10f4be5443c" />

Step 5: Now let's change the mode and owner and permissions of the /u02 directory.

code:
```
chown -R oracle:oinstall /u02 
```

code:
```
chmod -R 755 /u02
```

<img width="488" height="97" alt="image" src="https://github.com/user-attachments/assets/73df5126-0d4a-49da-9756-cbc5710fbae4" />

Step 6: Now lets create a control file in the **"/u02/sqlloader"** loaction. So exit from root and enter oracle dollar prompt.

code:
```
cd /u02/sqlloader
```
code:`vi control.ctl`

code:
```
load data
infile'/u02/sqlloader/Book1.csv'
insert
into table jobs
fields terminated by','
(name,job,salary,location)
```

<img width="316" height="213" alt="image" src="https://github.com/user-attachments/assets/f4920b07-5e1d-4001-bc3c-6abf32df2146" />

<img width="454" height="187" alt="image" src="https://github.com/user-attachments/assets/de8a10db-4125-4396-8ba5-3fb5e4f1452d" />

Step 7: Check the contents of control file.

code:
```
cat control.ctl
```

<img width="568" height="221" alt="image" src="https://github.com/user-attachments/assets/280941f2-6ec5-41eb-bc5e-b3d95d5e0f3a" />

Make sure your csv file location, table name and column names are correct.

<img width="571" height="221" alt="image" src="https://github.com/user-attachments/assets/e3bbca10-4352-4cfe-9ba0-e19733c1c6c7" />

Step 8: Now let's run SQL loader.

code:
```
sqlldr poco/oracle
```

control:`/u02/sqlloader/control.ctl`

<img width="780" height="373" alt="image" src="https://github.com/user-attachments/assets/5a273908-8e99-46c6-b853-ebebab78d193" />

Step 9: Now lets check the table.

code:
```
sqlplus / as sysdba
```

code:
```
conn poco/oracle
```

code:
```
select * from jobs;
```


<img width="775" height="478" alt="image" src="https://github.com/user-attachments/assets/3a40ecb3-2b3f-4a0e-a396-7c8ef55371d6" />

