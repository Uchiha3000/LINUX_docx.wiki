# Architecture Part 14

## Install oracle

Step 1: Login using the root user. Go to the no listed option. Then in username type root and password as oracle.

<img width="1918" height="1146" alt="image" src="https://github.com/user-attachments/assets/bf5dc27b-19fb-42de-8eda-4fac4e828c7e" />

Step 2: Once the machine opens and keep your terminal open. Now go to vmbox again,

<img width="868" height="681" alt="image" src="https://github.com/user-attachments/assets/2159cabc-897c-4ded-b1eb-0bdc4a6aa258" />
 
now right click  on the machine, and select settings

<img width="1918" height="945" alt="image" src="https://github.com/user-attachments/assets/ae7810d4-af39-4168-b43d-aa8524f0dd89" />

Step 3: Go to network and select NAT in the attached to option. This help to connect out server to internet.

<img width="968" height="622" alt="image" src="https://github.com/user-attachments/assets/7be21af4-63ef-44f7-9fb3-b0fb1ea5a46f" />

Step 4: Now go back to your machine and select network settings.

<img width="957" height="692" alt="image" src="https://github.com/user-attachments/assets/e0643a07-6486-4b9d-bfc9-fd0cc9999205" />

Make sure that the network is turned off. Then go to settings and in IPv4 make the IPv4 method automatic and apply.

<img width="582" height="531" alt="image" src="https://github.com/user-attachments/assets/d580f380-8129-4438-aa9e-981832a04b5a" />

Step 5: Then turn on the network.

<img width="965" height="697" alt="image" src="https://github.com/user-attachments/assets/aaf82f81-cad5-46e7-bc02-10b20afc5cb0" />

Step 6: Check if you are connected to the internet or not.

code: ping www.google.com

<img width="763" height="218" alt="image" src="https://github.com/user-attachments/assets/6bf4f2dc-3074-458b-9810-c92056facaf3" />

If you get a response like this, then that means you are connected. To make it stop **Ctrl+C**.

Step 7: Make the file location **'/u01/app/oracle/product/19.0.0/dbhome_1/'**.

code: mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1/

Step 8: Then go to the file location.

code: cd /u01/app/oracle/product/19.0.0/dbhome_1/

<img width="990" height="97" alt="image" src="https://github.com/user-attachments/assets/b112477d-b00c-4b4d-a968-855198c158b8" />

Step 9: Now we unzip the file **"LINUX.X64_193000_db_home.zip"**.

code: unzip /media/sf_software/LINUX.X64_193000_db_home.zip

<img width="920" height="60" alt="image" src="https://github.com/user-attachments/assets/874810c9-4a28-4030-beef-ae9add24e26f" />

Once the process completes something like this will show.

<img width="857" height="260" alt="image" src="https://github.com/user-attachments/assets/55af3ce8-87fc-4bf4-9a66-25875fbff4be" />

Step 10: Now we need to create user group.

code: 

groupadd -g 54321 oinstall

groupadd -g 54322 dba

groupadd -g 54323 oper

useradd -u 54321 -g oinstall -G dba,oper oracle

passwd oracle

<img width="729" height="261" alt="image" src="https://github.com/user-attachments/assets/f7ec4289-848b-4feb-a869-03e97a250bdb" />

[The password I have given here is **oracle**.]

Step 11: Now we are changing the read and write mode of u01 directory and changing the owner of u01 directory.

code: chmod -R 755 /u01

code: chown -R oracle:oinstall /u01

<img width="537" height="65" alt="image" src="https://github.com/user-attachments/assets/e7729b41-b3fa-41de-b4a9-94314e4b865d" />

Step 12: Now open the file **limits.conf**.

code: vi /etc/security/limits.conf

Step 13: Now we insert some parameters at the end of he file and save it.

code: 
oracle   soft   nproc    2047

oracle   hard   nproc    16384

oracle   soft   nofile   1024

oracle   hard   nofile   65536

oracle   soft   stack    10240

oracle   hard   stack    32768

code: esc+:wq

<img width="966" height="1088" alt="image" src="https://github.com/user-attachments/assets/ecbfad2b-5c65-4d87-8067-bf6c75253137" />

Step 14: Now we open sysctl.conf file.

code: vi /etc/sysctl.conf

Step 15: Now we input a few new lines in the end of the file and save it.

code:

fs.aio-max-nr = 1048576
fs.file-max = 6815744

kernel.shmall = 2097152
kernel.shmmax = 8589934592
kernel.shmmni = 4096

kernel.sem = 250 64000 100 4096
net.ipv4.ip_local_port_range = 9000 65500
net.core.rmem_default = 262144
net.core.rmem_max = 4194304
net.core.wmem_default = 262144
net.core.wmem_max = 1048576

<img width="959" height="721" alt="image" src="https://github.com/user-attachments/assets/c182a6e9-c4a6-48d5-9832-48513470de9b" />

Step 16: Now to bring the effect of the changes we made, type the code.

code: sysctl -p

<img width="526" height="240" alt="image" src="https://github.com/user-attachments/assets/1b402aed-b0a3-4e1d-8a02-f508b970e9b2" />


Step 17: Now we need to install some individual packages.

code: 

yum install -y bc binutils elfutils-libelf \

elfutils-libelf-devel fontconfig-devel \

glibc glibc-devel ksh libaio libaio-devel \

libXrender libXrender-devel libX11 \

libXau libXi libXtst libgcc \

librdmacm libstdc++ libstdc++-devel \

libxcb make smartmontools sysstat

<img width="693" height="135" alt="image" src="https://github.com/user-attachments/assets/1a728d82-531b-4d99-be47-25143a19db0a" />

After the installation is complete something like this is shown.

<img width="955" height="305" alt="image" src="https://github.com/user-attachments/assets/2d55c31b-eb9f-49ff-9251-610e18e95dbe" />

Step 18: Now we enter into a file in this file location **"/etc/selinux/config"**.

code: vi /etc/selinux/config

<img width="960" height="1113" alt="image" src="https://github.com/user-attachments/assets/ec8fdd00-50ca-4086-a1fb-a9d697692425" />

Step 19: Here we are changing SELINUX from enforcing to permissive.

<img width="960" height="456" alt="image" src="https://github.com/user-attachments/assets/946958fe-4b99-4aa8-b2ae-ea5626afdf0e" />

<img width="962" height="482" alt="image" src="https://github.com/user-attachments/assets/1f0c3153-9c16-49b9-bf44-b56967bde8a2" />

Now save and exit.

Step 20: Now we restart the machine by giving the command shown below.

code: init 6

<img width="525" height="97" alt="image" src="https://github.com/user-attachments/assets/66062198-f79b-488b-a62a-e502d583fbd4" />

Now all our prerequisite are done.

Step 21: Now login as oracle user, as soon as you enter the system, you get this screen, just skip everything.

<img width="1318" height="1085" alt="Screenshot 2026-01-12 012525" src="https://github.com/user-attachments/assets/398e8a84-031b-47e4-b12d-6aff852ecae5" />

<img width="1068" height="1046" alt="Screenshot 2026-01-12 012531" src="https://github.com/user-attachments/assets/a8fd227c-f201-4675-abc8-86440cd82251" />

<img width="1166" height="991" alt="Screenshot 2026-01-12 012540" src="https://github.com/user-attachments/assets/0bbbe035-0145-4317-b1fd-ed8fa05c5a05" />

<img width="1102" height="806" alt="Screenshot 2026-01-12 012600" src="https://github.com/user-attachments/assets/5f595842-a3f1-447f-87d5-e85bca02678c" />

<img width="1047" height="845" alt="Screenshot 2026-01-12 012608" src="https://github.com/user-attachments/assets/7903d943-9549-4824-992a-3a2b76f74640" />

<img width="1168" height="865" alt="Screenshot 2026-01-12 012628" src="https://github.com/user-attachments/assets/84f8b50e-66ad-4235-8e31-90e40721de98" />

Step 22: Now got to directory dbhome_1.

code: cd /u01/app/oracle/product/19.0.0/dbhome_1/

<img width="769" height="446" alt="Screenshot 2026-01-12 012754" src="https://github.com/user-attachments/assets/4987654c-3d1f-4b30-beed-cfa91d1e1c93" />

Step 23: Now we run installer.

code: ./runInstaller

<img width="487" height="46" alt="image" src="https://github.com/user-attachments/assets/2e09a542-bc22-4f5d-aeae-bd1c63779332" />

Step 24: Now after the previous step we get this screen make sure to select the following install options as Set up software only, then click on next.

<img width="1081" height="737" alt="image" src="https://github.com/user-attachments/assets/3fe7586d-d090-45ca-9406-c67e7438c5b9" />

Now we only need to click on next till 

<img width="896" height="691" alt="image" src="https://github.com/user-attachments/assets/dfab1fdc-7760-4be1-a29c-e36cf9088434" />

<img width="883" height="672" alt="image" src="https://github.com/user-attachments/assets/9f77b640-0640-4f42-9e0e-6f3669b9439a" />

<img width="853" height="660" alt="image" src="https://github.com/user-attachments/assets/4ae54507-72b9-4fbf-8f43-22589668320f" />

<img width="915" height="670" alt="image" src="https://github.com/user-attachments/assets/5c313435-c0fa-4ed6-ae05-ee16bb4f59e0" />

<img width="917" height="682" alt="image" src="https://github.com/user-attachments/assets/e3d310cd-ff80-48f7-b7a3-51ffb8d6d940" />

<img width="892" height="663" alt="image" src="https://github.com/user-attachments/assets/be75bac7-4e09-4a16-a28d-0fcb8f745e22" />

<img width="903" height="688" alt="image" src="https://github.com/user-attachments/assets/d4d7e815-65f7-4cb6-bbb3-2057fbcf02dd" />

<img width="925" height="695" alt="image" src="https://github.com/user-attachments/assets/86564e55-fcc4-418e-bc3f-0e2a75a6268b" />

<img width="948" height="736" alt="image" src="https://github.com/user-attachments/assets/9e8bff80-1b96-4d31-b9f1-2baf015b5426" />

As this is happeing open a new tab and login as root user, it's password is oracle.

<img width="934" height="280" alt="image" src="https://github.com/user-attachments/assets/810b4d06-c96a-417a-9a83-24cd204284c8" />

Step 25: Now these two file location has to executed in the root terminal.

<img width="1085" height="817" alt="image" src="https://github.com/user-attachments/assets/d5688b6e-2f4b-4fc8-93ae-e4d392dd83c6" />

code: /u01/app/oraInventory/orainstRoot.sh

code: /u01/app/oracle/product/19.0.0/dbhome_1/root.sh

<img width="1202" height="883" alt="image" src="https://github.com/user-attachments/assets/c4af9edd-7f33-4fd0-bbf7-e153155082ea" />

Now exit from the root terminal.

<img width="1168" height="969" alt="image" src="https://github.com/user-attachments/assets/309d9803-2c0c-4c59-af8b-5b63c11ad3a7" />

Now click ok and close.

<img width="1217" height="847" alt="image" src="https://github.com/user-attachments/assets/8bfa3b0e-1c7b-457f-a405-868ae86241a1" />

<img width="901" height="693" alt="image" src="https://github.com/user-attachments/assets/86946fbb-56ac-4764-832d-4f2b45059e23" />

Your application has been installed.

Step 26: Now only the installation of database is left.

code: cd /bin

code: ./dbca

Step 27: 

<img width="868" height="657" alt="image" src="https://github.com/user-attachments/assets/73982134-c20c-4105-b14f-e6775666a425" />

Click on advanced configuration and then next.

<img width="860" height="672" alt="image" src="https://github.com/user-attachments/assets/f6963d5d-eb50-4999-b530-5a572e499242" />

<img width="837" height="655" alt="image" src="https://github.com/user-attachments/assets/4d8732bb-b777-4488-8dcf-1c123cef2797" />

Set the database name, uncheck the create a container database option and next. I used akash

<img width="902" height="662" alt="image" src="https://github.com/user-attachments/assets/5983b0ec-fc91-4233-a13d-15ca1a2329a5" />

Click on the option 'use following for the database storage attribute'. As you  can see our database file location is set in **"{ORACLE_BASE}/oradata/{DB_UNIQUE_NAME}"**. Here {DB_UNIQUE_NAME} means database name which we set as **"akash"** and {ORACLE_BASE} means our oracle base location which is **"/u01/app/oracle"**. This location is important because all binary files are stored i.e. Data file, redo log file and control file.

<img width="873" height="708" alt="image" src="https://github.com/user-attachments/assets/05f7c593-ca90-4f54-9829-dba5f7b5a548" />

Stwp 28: In the fast recovery option check these two boxes, specific fast recovery area and enable archiving. With this we have enabled archive log location.

<img width="888" height="785" alt="image" src="https://github.com/user-attachments/assets/7ed7094f-2001-4cdc-a21d-631f86f67ae5" />

click on next 

<img width="840" height="653" alt="image" src="https://github.com/user-attachments/assets/9a0efd51-7bd0-45cb-aab4-9d741f2daa8e" />

Step 29: In configuration options, check all tabs and go to the tab Sample schema and check the box named "Add sample schema to the database". Then click on next button.

<img width="836" height="686" alt="image" src="https://github.com/user-attachments/assets/2fd09811-516b-4bf4-a234-c9ab49ebc884" />

Step 30: In management option click on next.

<img width="875" height="672" alt="image" src="https://github.com/user-attachments/assets/ba5ae315-c03d-437a-b27e-ba634961b5e4" />

When the Database configuration Assistant tab appears click on Yes.

<img width="858" height="735" alt="image" src="https://github.com/user-attachments/assets/bdcabf98-8608-41f9-b6a7-089f4ed64100" />

Step 31: When you are in User Credentials give all four password boxes the same password "oracle" and next.

<img width="870" height="726" alt="image" src="https://github.com/user-attachments/assets/4001d154-542c-4f70-b6ac-e8d908835798" />

Now click on yes.

<img width="866" height="756" alt="image" src="https://github.com/user-attachments/assets/692d85fc-707a-4a08-a4b3-5134077ac70c" />

Step 32: IN Creation Option click on next.

<img width="867" height="747" alt="image" src="https://github.com/user-attachments/assets/1136a592-f89e-4e1a-b809-a88ff20d48a4" />

Step 33: In summary click on finish.

<img width="845" height="676" alt="image" src="https://github.com/user-attachments/assets/66887662-f179-47da-aaaa-8ec1a76f1a16" />

Step 34: Now as you can see our Database is being made.

<img width="891" height="744" alt="image" src="https://github.com/user-attachments/assets/9777d563-4e2d-4c0a-a131-67609ce03116" />

Step 35: Now click on close to end the process.

<img width="897" height="710" alt="image" src="https://github.com/user-attachments/assets/bc894dc6-e3d2-4101-a334-b0229655b3e4" />

Step 36: Now check if the database is created or not. 

code: cat /etc/oratab

<img width="732" height="522" alt="image" src="https://github.com/user-attachments/assets/90db53d9-9627-4c89-8d59-fe9a13ff9798" />

Next check if you can connect to it or not.

<img width="795" height="429" alt="image" src="https://github.com/user-attachments/assets/1c0df57b-09b0-4c68-8deb-e24e0721451f" />

## What is the difference between user and schema? When we take backup, which backup do we take schema or user?  
Ans: When a user is created it is user, but the moment the user creates an object like table, etc. That moment it becomes a schema because now the user  has a  object inside it. Both are same, now a Hr user is both a user and schema, a schema because it has objects it. So when we take backup we take schema backup not user backup. 
