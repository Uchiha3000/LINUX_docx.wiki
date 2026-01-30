# Architecture Part 16

## Different types of Databases

In industry there are multiple databases like SQL Server, Postgress SQL, MySQL, etc.

## Database Link

Last time we connected from one machine to another machine database. Today we are going to perform a task which involves connecting from one database to another database on a different server and fetch data.

<img width="1481" height="571" alt="image" src="https://github.com/user-attachments/assets/a95c6c96-b9a7-4911-bda2-a83750c08edc" />

The client server connects to the local Database through Listener. It searches for some data and the data is sent back to the client server. Suppose if the data is not in the local database and is in a remote database, then the local database connects to the remote database, from the remote database the data is send to the local database and then from the local database the data is send to the client application.

For the creation of dblink a user has to be created, and he has to be given permission for the creation of dblink. For private dblink only the user who has created it can use it. For public dblink any user in the server can use the dblink.

DB links are of two types- Public and Private dblink

## Creating Database link

Step 1: Open both of your machine from VMBox.

Step 2: Check both of their databases and connect to them. Here in machine 1 we are connecting to prod database and in machine 2 we are connecting to Akash database.

code: cat /etc/oratab

<img width="1917" height="1071" alt="image" src="https://github.com/user-attachments/assets/ad0eb92c-b0cf-4eba-881a-f23fabd4ec41" />

Step 2: Next is the creation of listener from whom we are taking the data. Here we are creating the listener in machine 1 since we want to connect to machine 1 from machine 2. Since it already has a listener file we just need to edit it.

code: vi listener.ora

<img width="962" height="1077" alt="image" src="https://github.com/user-attachments/assets/58feee7f-0be1-4c94-9eb9-095b387d2241" />

When creating listener make sure you check the ip address that the listener file has, matches with the ip address of server the listener file is in.

<img width="956" height="912" alt="image" src="https://github.com/user-attachments/assets/e65f4b59-778b-4869-8ebb-a7f3b3e2c894" />

See both of the ip address and database name matches.

Step 3: Start the listener file.

code: lsnrctl start listener

<img width="964" height="582" alt="image" src="https://github.com/user-attachments/assets/992004ca-dc0b-4027-aa29-8bfd0a18c903" />

Step 4: Next check the service file "tnsnames.ora" and make sure you have inputted correct ip address and database name.

code: vi tnsnames.ora

<img width="961" height="1063" alt="image" src="https://github.com/user-attachments/assets/d4cb34e7-5944-4d24-99d9-4b8080f51b97" />

Step 5: Check if the service is working or not by tnsping in machine 1 where this service is generated.

code: tnsping prodtns

<img width="962" height="270" alt="image" src="https://github.com/user-attachments/assets/a86bb0b9-eab3-408f-bea3-714cd966c464" />

Step 6: Next step is to send the tnsnames.ora file to machine 2.

code: scp tnsnames.ora oracle:10.104.190.159:/u01/app/oracle/product/19.0.0/dbhome_1/network/admin

<img width="1918" height="516" alt="image" src="https://github.com/user-attachments/assets/6db95284-3d88-4780-911c-6fc19360ae43" />

Step 7: Disable firewall on both machines.

code: systemctl stop firewalld

<img width="1918" height="960" alt="image" src="https://github.com/user-attachments/assets/ef5b6420-6878-474a-b522-e5086683b260" />

Give the password "oracle" and both of the firewalls should be disabled.

Step 8: Now tnsping the service file "tnsnames.ora" in machine 2.

code: tnsping prodtns

<img width="1918" height="692" alt="image" src="https://github.com/user-attachments/assets/54b87307-105b-464d-b728-d54085b2c556" />

Step 9: Now login to SQL in machine 2 as sys user and Create a user who has permission to create a public DBlink and session. 

[In machine 2 enter SQL]

code: sqlplus / as sysdba

code: create user akash identified by oracle quota unlimited on users;

code: grant create session, create public and private database link to akash;

code: grant create database link to akash;

<img width="960" height="402" alt="image" src="https://github.com/user-attachments/assets/0c5ae359-dae3-4653-9bbe-1a5a1c0831e9" />

<img width="536" height="101" alt="image" src="https://github.com/user-attachments/assets/51829b77-64f2-4a9c-8eec-83f2f3c15c92" />

Step 10: Login as the user and create the dblink.

[In machine 2]

code: conn akash/oracle

code: conn akash/oracle

code: create public database link hr_link using 'prodtns';

_**[Note: This image  shown below 👇contains half code, so it might cause problem later please follow the code written above ☝️.]**_

<img width="449" height="174" alt="image" src="https://github.com/user-attachments/assets/77b0289a-4637-41d3-9f8c-d06ea51c18cb" />

Step 11: Now using the dblink called hr_link we get employee_id and first_name from employees table.

code: select employee_id, first_name from employees@hr_link;

<img width="769" height="805" alt="image" src="https://github.com/user-attachments/assets/e46bba0f-7f3c-4d53-bba8-571e52d4d80a" />

<img width="592" height="510" alt="image" src="https://github.com/user-attachments/assets/39d7bf3c-dea7-4ff7-a80b-8adb28ffc383" />

Your dblink has been created and it is working because employees table is in machine 1 not machine 2.

## How to check all db links and its owner?

code: conn / as sysdba

code: desc dba_db_links

Or

code: desc v$dblink

[Both can be used to find out all dblinks. Here we are using dba_db_links.]

code: col db_link for a20

code: col owner for a20

code: col username for a10

code: col host for a20

code: col created for a20

code: set line 200


code: select owner, db_link, username, host, created from dba_db_links;

<img width="866" height="150" alt="image" src="https://github.com/user-attachments/assets/8a4fea59-ab4a-4533-a920-ff4e36f71a1c" />

## How to create a private dblink?
Ans: Make sure your machine 1 has listener started. Both machines fire wall should be disabled. Both of their network should be connected. In machine 2, tnsping prodtns should be done.

Step 1: Login to the user which has permission to create private db link.

code: conn akash/oracle 

Step 2: Now write the code for creating a private DBlink.

code:  create database link hrdblink connect to hr identified by oracle using '(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST = 10.104.190.158)(PORT = 1521)))(CONNECT_DATA=(SERVER = DEDICATED)(SERVICE_NAME = prod)))' ;

[**Note:** We are getting this **'(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST = 10.104.190.158)(PORT = 1521)))(CONNECT_DATA=(SERVER = DEDICATED)(SERVICE_NAME = prod)))'** from the file tnsnames.ora.

<img width="1918" height="690" alt="image" src="https://github.com/user-attachments/assets/db5dcdf0-887f-4941-b914-e727e70f663e" />

]

**OR**

code: create database link hrdblink connect to hr identified by oracle using 'prodtns';

<img width="1919" height="134" alt="image" src="https://github.com/user-attachments/assets/1ceacfff-6b2f-4cb1-ac0c-1832828f5c99" />

Step 3: Next check if the private DBlink works or not by testing it a SELECT query.

code: elect employee_id, first_name from employees@hrdblink;

<img width="672" height="279" alt="image" src="https://github.com/user-attachments/assets/f030e81b-508d-4892-a8c2-8f58e2fab610" />

<img width="415" height="236" alt="image" src="https://github.com/user-attachments/assets/0fe27716-8cdf-4ed2-90c5-6b87f6afbdf7" />

## How to check all DBlink?
Ans: Make sure you are logged in as sys user. Set all the columns size and page size.

Code: select owner, db_link, username, host, created from dba_db_links;

<img width="988" height="585" alt="image" src="https://github.com/user-attachments/assets/1ca02335-5f43-4765-9ed2-243bc263a33e" />

[Note: When we create public DB link the owners name will be written as public, and when we create private DB link the owners name will the users name who created it.]

## Check if this statement is true or not "Anyone can access public DB link"?

Step 1: Create a user and grant him the privilege of creating session.

code: create user Sus identified by oracle quota unlimited on users;

<img width="729" height="211" alt="image" src="https://github.com/user-attachments/assets/99c10f86-78b0-4565-b5ec-7962db229670" />

Step 2: Connect to the user and use the public db link.

code: conn Sus/oracle

code: select employee_id, first_name from employees@hr_link;

<img width="715" height="292" alt="image" src="https://github.com/user-attachments/assets/bb61c3f9-2f83-40ab-9abe-ba8f4c93595c" />

### DDL statements are not allowed to use, using DBlink.

## Updating or Inserting a table values using DBlink

Step 1: Create a table named test_dblink in machine 1 in HR user.

code: 

create table test_dblink(
      id number(3),
      name varchar2(10)
     );

<img width="570" height="243" alt="image" src="https://github.com/user-attachments/assets/547687cd-39e7-48b2-82c7-e9d2ff66c94c" />


Step 2: Insert values in the table in machine 2 using dblink and commit it.

code: insert into test_dblink@hr_link values(1,'RAJ');

<img width="527" height="80" alt="image" src="https://github.com/user-attachments/assets/6398f6ba-979a-4be4-8885-1ddb99282348" />

code: commit;

<img width="1927" height="268" alt="image" src="https://github.com/user-attachments/assets/a1a3e527-5ce0-4f0f-b7a0-8e858b2e2f1b" />

As you can see that after we commit the values in machine 2 we can see the values have been updated in machine 1.

<img width="1927" height="268" alt="image" src="https://github.com/user-attachments/assets/54ce528d-1850-4317-9fd0-85c2239f877a" />

## How to drop a dblink?
Ans: For public Dblink the sys user can drop it and no one else.

code: drop public database link [public dblink name];

<img width="499" height="75" alt="image" src="https://github.com/user-attachments/assets/7b778168-0e8f-466c-b236-5c0ccf126fd6" />

For private DBlink only th owner can drop it so make sure you login as the owner.

code: drop database link [private dblink name];

![WhatsApp Image 2026-01-09 at 8 42 34 PM](https://github.com/user-attachments/assets/06307ff6-82dd-4ec9-98ed-1037faed7961)

For local database there is client application so it has listener, for remote database the client application is the local database, so it too has a listner.