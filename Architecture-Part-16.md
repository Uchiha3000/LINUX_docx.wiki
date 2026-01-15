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