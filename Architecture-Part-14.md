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

code: unzip media/sf_software/LINUX.X64_193000_db_home.zip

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

Step 21: