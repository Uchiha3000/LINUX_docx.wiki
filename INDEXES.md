# INDEXES

Suppose in a book you are trying to find a chapter; we go to the index or contents of the book to find the chapter name and page number so that we can easily find it. If there was no index in the book we would have to search the whole book to look for that particular chapter. Similarly, when doing a query without index the server process will have to search the whole tabe for that particular column in the table. With the help of an index, this process will take much less time as instead of searching the whole table, the process will search the index and bring that particular record. 

_**Index is set on specific column of a table. Also only a index can be set on a single column, which means it is either b-tree index or bitmap index**_

## What are the types of index?

**Ans:** There are two types of indexes: **Bitmap** and **B-tree**.

## What is the difference between B-tree and Bitmap indexes?

**Ans:**

|B-tree|Bitmap|
|------|------|
|It is used for high cardinality. Which means it is used for unique values.|It is used for low cardinality. Which means it is used for duplicate values.
|For exmaple- Mobile number, gmail, empid, addhaar number.| For example-Gender, Name, Location.|

##  How to create a index or btree index?

Step 1: Open the database.

<img width="671" height="438" alt="image" src="https://github.com/user-attachments/assets/232280ee-83b8-43a0-acb7-a9d435e915d6" />

Step 2: Login to HR user and create a table and insert values into the table.

code:
```
create table t1 
    (
    id number(3),
    name varchar2(20),
    sal number(6)
    );
```

code:
```
insert into t1(id,name,sal) values(&id,'&name',&sal);
```
<img width="935" height="900" alt="image" src="https://github.com/user-attachments/assets/f131fb70-a241-42d6-aff8-a97fed869011" />

Step 3: Now we create a index.

code:
```
create index ind_t1_id on t1(id);
```

<img width="430" height="172" alt="image" src="https://github.com/user-attachments/assets/0c59de6a-79a9-45ba-b526-f832fc99a7d6" />

Step 4: Now we open a second terminal and make time turned on beside SQL prompt.

code:
```
set time on
```

<img width="458" height="172" alt="image" src="https://github.com/user-attachments/assets/03b6d06e-6e0f-4c22-a2a1-160f25190916" />

Step 5: Now we have to set autotrace for HR user. Since we are doing this from HR user. This is used to show how a query is run, or simply explain the query process. But there are steps for setting autotrace on.

So we run the sql file called plustrce.sql. Remember to login to sysdba user first.

code:
```
 @?/sqlplus/admin/plustrce.sql
```

<img width="776" height="667" alt="image" src="https://github.com/user-attachments/assets/5a672aae-dfff-47ff-a50e-56cbdf35cb08" />

As soon as we run this command this sql file, other commands are executed by reading the plustrce.sql file. This commands are creation of a role called plustrace and some object privilege are granted to this role. 

Step 6: Now we grant this plustrace role to hr user.

code:
```
grant plustrace to HR;
```

<img width="522" height="152" alt="image" src="https://github.com/user-attachments/assets/4d8611a4-1054-49fa-963a-7d0e1232a06c" />

Step 6: Connect to Hr user again and set autotrace on.

code: ``conn hr/oracle``

code:
```
set autotrace on;
```

Step 7: Now with using autotrace we can check how much time and resource is used when running a simple select query.

code:
```
select * from t1 where id=2;
```
<img width="941" height="791" alt="image" src="https://github.com/user-attachments/assets/7da54113-4548-4cac-acc1-cb82e796e5f6" />

Step 8: Now lets search using index.

code:
```
select * from t1 where id=2;
```

<img width="1082" height="821" alt="image" src="https://github.com/user-attachments/assets/4a54c85e-bce4-4763-9479-acb9178a3aeb" />

##  How to create a bitmap index?

code:
```
create bitmap index ind_t1_name on t1(name);
```

## How to check which index is created for which column?

Code:
```
select INDEX_OWNER,INDEX_NAME,TABLE_OWNER,TABLE_NAME,COLUMN_NAME from dba_ind_columns where TABLE_NAME='T1';
```

<img width="1175" height="723" alt="image" src="https://github.com/user-attachments/assets/6f898df1-bda9-44d1-99f1-614578548400" />


## Uses of Index:-

code:
```
select index_name, blevel, leaf_blocks, distinct_keys, num_rows, clustering_factor, status from user_indexes where index_name = 'IND_T1_ID';
```

<img width="1532" height="160" alt="image" src="https://github.com/user-attachments/assets/35f76dc9-5002-4579-8eab-f9f3d1b8ec9d" />

Blevel indicates btree level. 

Distinct_keys indicates how many values are up to date. 

NUM_ROWS indicates the total number of rows in the table at the time the index statistics were gathered.

CLUSTERING_FACTOR indicates how closely the physical order of table rows corresponds to the order of the index keys.

STATUS valid indicates the index is being used. If the index is not being used then it will show invalid. If this happens, we have to validate the index or else the system will perform very poorly. 

### How to validate index if it is invalid?

code:
```
ANALYZE INDEX IND_T1_ID VALIDATE STRUCTURE;
```

<img width="602" height="128" alt="image" src="https://github.com/user-attachments/assets/8b3708a5-ebc3-4fcc-85c6-60c71d3d07f7" />

### How to rebuild a index?

code:
```
ALTER INDEX IND_T1_ID REBUILD;
```
We do the command below to rebuild the index in the production database where there is nonstop transaction.

code:
```
ALTER INDEX IND_T1_ID REBUILD ONLINE;
```

### How to gather index statistics?

code:
```
BEGIN
DBMS_STATS.GATHER_INDEX_STATS(
ownname => HR
indname => 'IND_T1_ID'
);
END;
```

### How to monitor the usage of index?

code:
```
ALTER INDEX ind_t1_id MONITORING USAGE;
```

Now a monitoring alert has been set to the index, now any usage of index will be tracked. We can do the monitoring using this query.

code:
```
SELECT index_name, used FROM v$object_usage WHERE index_name = 'IND_T1_ID';
```

<img width="946" height="272" alt="image" src="https://github.com/user-attachments/assets/95a02a57-7d25-45f1-a645-8c6f5430968d" />

### How to turn off monitoring of an index?

code:
```
ALTER INDEX ind_t1_id NOMONITORING USAGE;
```

<img width="552" height="125" alt="image" src="https://github.com/user-attachments/assets/5d6349b7-6f2c-4265-b9f9-a36d2cf3aecd" />
