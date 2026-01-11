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



