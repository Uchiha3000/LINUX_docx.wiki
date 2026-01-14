# Session 2025 12 22

## Changing the adapter in the machine 1.

Step 1: Right click on the machine and choose settings.

<img width="723" height="890" alt="image" src="https://github.com/user-attachments/assets/030fc8d3-7a38-4015-8135-dddcb796b059" />

Step 2: In the settings go to network.

<img width="961" height="630" alt="image" src="https://github.com/user-attachments/assets/f65eb487-590f-407d-b585-19dee279628b" />

Step 3: In network, choose Bridged Adapter in the Attached to options. Plus choose Allow All in Promiscuous Mode, then select ok.

<img width="963" height="642" alt="image" src="https://github.com/user-attachments/assets/a38c4ce0-f009-43be-b8d1-09f4e4e5833b" />

## Changing the adapter in the machine 2.

Step 1: Right click on the machine and choose settings.

<img width="723" height="890" alt="image" src="https://github.com/user-attachments/assets/030fc8d3-7a38-4015-8135-dddcb796b059" />

Step 2: In the settings go to network.

<img width="961" height="630" alt="image" src="https://github.com/user-attachments/assets/f65eb487-590f-407d-b585-19dee279628b" />

Step 3: In network, choose Bridged Adapter in the Attached to options. Plus choose Allow All in Promiscuous Mode, then select ok.

<img width="963" height="642" alt="image" src="https://github.com/user-attachments/assets/a38c4ce0-f009-43be-b8d1-09f4e4e5833b" />


[In a vitual machine we can have 4 adaptars.]

<img width="698" height="400" alt="image" src="https://github.com/user-attachments/assets/4721ccb0-df14-4ddf-bde5-82113468173a" />

## Q. How to change the adapter settings?
Ans: 

Step 1: Go to this button and make sure it is wired off.
Step 2: We have to make sure to check out the network in our windows. To do that go to terminal in windows and type "ipconfig". It is the command to display our windows ip settings.

<img width="1353" height="1072" alt="image" src="https://github.com/user-attachments/assets/5e72bc29-30a0-4fff-b7bf-a160e279b6a5" />

Our local ip address: 10.204.103.157

The first three octet numbers should be same i.e. 10, 50 and 90. We can change the forth octet because in a network every machine should have identical address. For example, in a building every flat number is different but the rest of the address i.e. street name, city and zip code are same.

Step 3: GO to wired settings.

<img width="947" height="763" alt="image" src="https://github.com/user-attachments/assets/cb02e62c-13cd-4705-8f75-1a1ebdec4539" />

Step 3: GO to the gear option in the wired section.

<img width="930" height="713" alt="image" src="https://github.com/user-attachments/assets/fc072baa-1984-4178-848f-371b5b5c6f7a" />

In the wired dialog up box go to the IPv4 tab and fill the address section.

Address- 10.204.103.158 (Make sure it is one above the ipaddress of the windows i.e. 10.204.103.157)

Netmask- 255.255.255.0

Gateway- 10.204.103.114 (You can put the gateway or don't but you can get the gateway information from the ipconfig code put in the terminal.)

Then press Apply.

<img width="594" height="545" alt="image" src="https://github.com/user-attachments/assets/29994af6-a0d4-43e2-9493-3272c8c9d2de" />

Step 4: Start the network and close it.

<img width="960" height="721" alt="image" src="https://github.com/user-attachments/assets/b3a60a98-7f93-410f-a6ab-b38ea9059a8c" />

Step 5: Repeat the same process for the second machine but don't give the gateway in this or you can give.

<img width="1241" height="1002" alt="image" src="https://github.com/user-attachments/assets/f0264c59-b824-4377-9271-56b9e151706e" />

Plus start the network.

<img width="998" height="697" alt="image" src="https://github.com/user-attachments/assets/44401a22-ee0b-4e6e-ac5a-6cc63ea3230d" />

## Q. How to check our ip address in the VM box machines?
Ans: Go to the terminal and type "ifconfig".

<img width="752" height="556" alt="image" src="https://github.com/user-attachments/assets/b855aafa-7814-4efd-9ce2-038b1672666c" />

## Q. How to check if our ip is correctly configured?

Ans: In the terminal type "ping  10.204.103.159" i.e. ping [ipaddress of the machine in VM box].

<img width="768" height="585" alt="image" src="https://github.com/user-attachments/assets/5444a554-4648-451f-9265-776039079cdc" />
  
If you see a time out or other things then our ip is not configured properly.

<img width="972" height="1086" alt="image" src="https://github.com/user-attachments/assets/f81b8e4b-a0b1-4986-bc7b-26c80213afa7" />

As you can see both of our ip's are configured properly.

## Q. How to disable the firewall?
Ans: 
Step 1: In terminal type "systemctl stop firewalld"

<img width="520" height="190" alt="image" src="https://github.com/user-attachments/assets/c9a22cda-74db-4547-87c4-a60ea61fc68c" />

Step 2: Give root user password i.e. oracle.

<img width="964" height="1093" alt="image" src="https://github.com/user-attachments/assets/288225e9-e1ce-41f3-abab-69d45ed696c5" />

[There are two way to stop a firewall one is disabling it and the other one is permanently stop it. If we disable it we can restart it or enable it again, but permanently stopping it means we cannot restart it again.]

[Disable firewall on both machines.]

Firewall is a network component. It protects our machine from viruses, trojans, and spam. There are two types of firewall one hardware and one software. We are disabling software firewall.

## Q. How to send a file from one machine to another?
Ans: For this we need to make sure both machines have their firewall disabled.

Step 1: In the machine with ip address " 10.204.103.158" create a file named network.test and in it write the calendar of 2026.

<img width="535" height="134" alt="image" src="https://github.com/user-attachments/assets/b826139a-37ab-47be-925d-6e1d25c7ba46" />

Step 2: Now from the machine  " 10.204.103.158" I will copy and paste the file in machine " 10.204.103.159". For copying a file in network we have to do secured copy. plus give the password, here it is "oracle".

code: scp network.test akash@ 10.204.103.159:/home/akash/

[scp filename destination-file-name@destination-ip-address:destination-file-location ]

<img width="911" height="321" alt="image" src="https://github.com/user-attachments/assets/4cadd98b-6522-4384-860c-1e16862893b6" />

Step 4: Check the destination machine.
 
<img width="564" height="232" alt="image" src="https://github.com/user-attachments/assets/8c5192ec-094b-4668-b66c-67df763bc9d5" />

## Q. How to take a file from a machine?
Ans: From the machine named " 10.204.103.159" we will put code and take a file named "dummy.test" from the machine named " 10.204.103.158".

Step 1: Create a file named dummy.test in the machine with ip address "10.204.103.158".

code: cal 2026 > dummy.test 

<img width="442" height="61" alt="image" src="https://github.com/user-attachments/assets/ceec32d7-ec1f-4a46-8246-a5b8e9dc2a60" />

<img width="601" height="318" alt="image" src="https://github.com/user-attachments/assets/b826d3a7-254c-426a-843d-783534ea132f" />


Step 2: In the machine with ip address "10.204.103.159" write the code to take the file from the machine "01.50.90.158".

code: scp oracle@10.204.103.158:/home/oracle/dummy.test /home/akash/

[scp file-location-home@file-location-ip:file-location file-destination]

<img width="915" height="157" alt="image" src="https://github.com/user-attachments/assets/d7f997d8-2636-47a7-b5d5-8e3f6d65d4bd" />

Step 3: Give the "oracle" password.

Step 4: Check if the file was transferred or not.

<img width="644" height="225" alt="image" src="https://github.com/user-attachments/assets/f3cfac69-bc2a-42c6-a548-fbb3b6da3369" />

## Q. How to connect both of our virtual machines to putty?
Ans: \\\\\\\\\\\\\\\\\\\\\\\\\\\\\

## Q. What is listener in Database Architecture?
Ans: In instance, in server there is a process known as listener. It waits for a user to come and when user arrives it asks the user where he wants to connect in the Database, like table, user, etc. Then it connects the user there. After doing its job it waits for the next user. It basically connects the user process with the sever process.

For example, if we want to talk to a person named Dhanraj who is working in xyz company. We call xyz company and the receptionist picks up the call and connects us to Dhanraj. Then she leaves and listens to others call. The receptionist here is Listener.

Suppose a user cannot connect to the DB then, the first thing a DBA needs to check is if the listener is okay or not.

<img width="985" height="542" alt="image" src="https://github.com/user-attachments/assets/d312c124-a57f-493b-90f6-b21214835d5b" />


## Q. How to create a Listener?
Ans: There are two ways:- 

1. netmgr- network manager-> IN windows server if oracle database is installed then we use netca.

2. netca- network configuration assistant-> 

Step 1: set the environment.

<img width="714" height="212" alt="image" src="https://github.com/user-attachments/assets/8d479a1f-6976-479c-822d-6508b1f8c569" />

Step 2: Then temporarily exit the sql prompt.

Step 3: Then code: netmgr

Step 4: This dialogue box will appear.

<img width="827" height="654" alt="image" src="https://github.com/user-attachments/assets/2725a913-0d44-4d8a-a13c-9b4e2c1a3257" />

Step 5: Click on the plus sign of the local.

<img width="827" height="653" alt="image" src="https://github.com/user-attachments/assets/25f5d04c-4b9a-4a07-ac42-e7cad383aad6" />

Step 6: Click on the listeners. the click on the green plus sign on the left hand side. Then give name to your listener.  

<img width="772" height="622" alt="image" src="https://github.com/user-attachments/assets/eb7ee277-9f2f-4670-887b-813c912168db" />

Step 7: Set the location to listening location and in host five your ip address of the machine.

<img width="786" height="626" alt="image" src="https://github.com/user-attachments/assets/9dd80f94-afa7-4aff-9b16-9cc1bc77f215" />

Step 8: In the tab above select the database services. In it give the database name and sid. Then add database.  

<img width="792" height="652" alt="image" src="https://github.com/user-attachments/assets/7c96a0a8-429e-440d-aeb8-48c0689a94eb" />

<img width="469" height="297" alt="image" src="https://github.com/user-attachments/assets/faaafc3c-5ee9-4626-8404-2b47e6170824" />

Step 9: In file tab click on save network configuration and next click exit.

<img width="793" height="620" alt="image" src="https://github.com/user-attachments/assets/996002a7-a643-40f1-9845-4c4d92885346" />

Our listener is set.
 
## Q. What is port?
Ans: Whenever any application in one computer sends data to another application of a different computer then it sends using IP Address and MAC Address but how does our computer know that this data is for a specific application and this data is sent by any specific application? There comes the concept of Port.

For instance, imagine your [MAC Address ](https://www.geeksforgeeks.org/computer-networks/mac-address-in-computer-network/)or [IP Address ](https://www.geeksforgeeks.org/computer-science-fundamentals/what-is-an-ip-address/)as the PIN code of the nearest Post Office and your house address as a Port. Whenever any parcel is sent to you it gets received by the nearest post office and then it is identified by your address where to deliver that parcel. Similarly in a computer data is first received using their IP or MAC address then it is delivered to the application whose port number is with the data packets.
Now every time any application sends any data, it is identified by the port that which the application sent that data and the data is to be transferred to the receiver application according to its port. We often call port as port number.

In the [OSI Model](https://www.geeksforgeeks.org/computer-networks/open-systems-interconnection-model-osi/) ports are used in the Transport layer. In the headers of Transport layer protocols like [TCP and UDP](https://www.geeksforgeeks.org/computer-networks/tcp-and-udp-in-transport-layer/), we have a section to define port(port number). The network layer has to do nothing with ports, their protocols only care about IP Addresses.

Ports are assigned by computer i.e. operating system to different applications. Ports help computer to differentiate between incoming and outgoing traffic. Since the port is a 16-bit unsigned number it ranges from 0 to 65535.

Any website we open the browser port is 80.

## Q. How to check on listener file?
Ans: 

Step 1: Go to the file location.

code: cd /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/

code: ls -rtl

<img width="735" height="151" alt="image" src="https://github.com/user-attachments/assets/bf05db2f-46b5-4e83-976c-ee1dc0eff7e6" />

## Q. Open the listener file.
code: vi listener.ora 

<img width="958" height="616" alt="image" src="https://github.com/user-attachments/assets/32de84bf-5c46-4911-b43b-2fc0c188fe1f" />

As you can see we have all the things in listener file that we set up before.

## Q. How to start a listener file?
code: lsnrctl start listener

<img width="908" height="632" alt="image" src="https://github.com/user-attachments/assets/66bf92e6-eb9b-4167-991b-5c0cd5f1daad" />

## Q. How to stop a listener file?
code: lsnrctl stop listener

<img width="767" height="203" alt="image" src="https://github.com/user-attachments/assets/5ff9dd02-aa0d-4653-916a-aec2767c2f22" />

## Q. How to check if listener is working or not?
code: lsnrctl status listener

<img width="494" height="37" alt="image" src="https://github.com/user-attachments/assets/fbb3cb60-a189-411c-8372-636b80fafa98" />

## Q. What is another way of starting listener?
Step 1: Type the code given below in dollar prompt.

code: lsnrctl

Step 2: Inside lsnrctl prompt type start and your listener name.

code: start lsnrctl

Step 3: Now to exit from lsnrctl prompt just type exit.

code: exit 

<img width="960" height="752" alt="image" src="https://github.com/user-attachments/assets/3d8065d8-99bf-4a30-860b-9920d1ba040b" />


[Note: listener is a process that is there in the server, if there is no listener then the user cannot connect to database. Users has service name]

## Q. How to create a service?
Step 1: Just like creating a listener type the code "netmgr" in dollar prompt.

code: netmgr

<img width="343" height="25" alt="image" src="https://github.com/user-attachments/assets/9cb90895-6c23-47d5-8210-96e68a0f30dc" />

Step 2: After typing this a dialogue box named "Oracle Net Manager......." will open.

<img width="807" height="427" alt="image" src="https://github.com/user-attachments/assets/19de1658-a344-4aa2-8133-51134c09e1a1" />

Step 3: In this dialog box click on the plus sign beside Local.

<img width="791" height="423" alt="image" src="https://github.com/user-attachments/assets/958f231e-83f9-482a-907a-badd43921ac9" />

Step 4: Click on Service Naming and click on the green plus on the left side. 

<img width="790" height="536" alt="image" src="https://github.com/user-attachments/assets/3587cd81-2cf2-42e8-9473-b6af007ceb31" />

Step 5: Once you do the above instruction a new dialogue box will appear asking for you name the service. We give the name of service as "prodtns". Then we click on next.

<img width="620" height="367" alt="image" src="https://github.com/user-attachments/assets/b94f9391-96a9-4310-88f6-882c0a5c9b31" />

<img width="622" height="365" alt="image" src="https://github.com/user-attachments/assets/0dfa56f7-41ca-4780-b7c3-b1a51823ae40" />

Step 6: Since we are connecting through tcp/ip, it will be selected. Just click on next.

<img width="622" height="380" alt="image" src="https://github.com/user-attachments/assets/ba51a799-e9e1-4d9d-811c-87a8392d0c9c" />

Step 7: Now we have to give the servers ip address where the database resides in the Host Name. Keep the port as 1521. Then click next.

<img width="602" height="356" alt="image" src="https://github.com/user-attachments/assets/89612889-cd0b-4fe5-9c09-79aefd1ec739" />

Step 8: Give the database name i.e. prod. 

<img width="644" height="353" alt="image" src="https://github.com/user-attachments/assets/17f955fa-5157-48c4-90f1-e4bf826f300d" />

Step 9: Set the connection type to shared database or dedicated server, what ever you want. We are using dedicated server here.

<img width="643" height="367" alt="image" src="https://github.com/user-attachments/assets/3be893f6-d0ef-4eb5-aa02-15492b1b9c29" />

Then click on finish.

<img width="622" height="360" alt="image" src="https://github.com/user-attachments/assets/cc4eb945-68b5-496e-a7d0-7130bc7587f3" />

Step 10: Next on the right side we can see the service, in the file tab we click on save network configuration and exit.

<img width="777" height="458" alt="image" src="https://github.com/user-attachments/assets/c2cf09ea-f39f-474f-9df9-ae7e42cbca7f" />

## Q. What is in the file called tnsnames.ora?

<img width="726" height="186" alt="image" src="https://github.com/user-attachments/assets/d89c04f4-d596-461f-8ced-1cb1cd6c321d" />

Ans: It contains the information we put in creating the service.

code: vi tnsnames.ora

<img width="958" height="452" alt="image" src="https://github.com/user-attachments/assets/ddeb6d03-89a0-403a-aa6f-2933c579d17b" />

## Q. How to send tnsnames.ora to machine 2 or the other machine?
Ans: We will do it the same way as shown previously.

As you can see we used the code: "scp..." to copy the file from this white terminal machine to black terminal machine.

<img width="1912" height="1093" alt="image" src="https://github.com/user-attachments/assets/91ba0435-29e3-4810-9715-c92b9268d6d4" />

Step 1: Go to the file location: **"/u01/app/oracle/product/19.0.0/dbhome_1/network/admin/"** where tnsnames.ora is present.

Step 2: Check in the second machine, here akash, check if there is tnsnames.ora file.

Step 3: Then in machine 1 (here oracle), send the file using this code.

code: scp tnsnames.ora akash@10.139.180.159:/home/akash/

**OR**

code: scp tnsnames.ora oracle@10.139.180.159:/u01/app/oracle/product/19.0.0/dbhome_1/network/admin/

[Note: The ip address 10.139.180.159 shown in the code is ip address for machine 2 or akash.]

Step 4: They will ask password for machine 2 give them the password.

Step 5: If the file is successfully transferred then this message will be shown.

<img width="959" height="147" alt="image" src="https://github.com/user-attachments/assets/1d1c54b2-47eb-45f9-b18e-5a44d17c5ad8" />

Step 6: Check in machine 2 if the tnsnames.ora file has come or not by using the code: **ls-rtl**

<img width="1924" height="1105" alt="image" src="https://github.com/user-attachments/assets/0e6029fb-f89d-46e7-9c0b-1c8d4191529a" />

[Note: As you can see both file have the same content.

<img width="1919" height="1114" alt="image" src="https://github.com/user-attachments/assets/6b4a764e-fcc2-4fb2-a321-1117c32dee2f" />]

## How to test the connection between two servers?
Step 1: In machine2 where you send the tnsnames.ora file. Set the environment there.

Step 2: Now we need to check if the tnsnames.ora will work or not.

code: tnsping prodtns

<img width="943" height="290" alt="image" src="https://github.com/user-attachments/assets/c21d3a55-f068-4d94-8164-00bf84d169a7" />

If this ok comes then it is working. It means that your tns is able to connect to the listener.

Step 3: If our listener is closed then our tns won't connect.

[In machine 1]

code: lsnrctl stop listener

<img width="961" height="144" alt="image" src="https://github.com/user-attachments/assets/f5f87d97-f1af-4726-acf6-73e57a5d9061" />

[In machine 2]

code: tnsping prodtns

<img width="944" height="235" alt="image" src="https://github.com/user-attachments/assets/114f946d-1dfd-4e12-a041-0e1694052bea" />

[Note: Make sure you start your listener and connect with tns.

<img width="1918" height="1108" alt="image" src="https://github.com/user-attachments/assets/b2916d59-965e-4f51-b72b-60e43642cfc5" />

]

## How to connect from machine 2 to the database of machine 1?
Step 1: Check if any database is runninf from both machine.

code: ps -ef | grep pmon

<img width="1918" height="501" alt="image" src="https://github.com/user-attachments/assets/e19e33f5-e131-4920-9c71-6887580f72d2" />

As you can see only one prod database is running in machine 1.

Step 2: Connect to prod database from machine 2.

code: sqlplus hr/oracle@prodtns

Step 3: Write a query for employees table, which is in prod database from machine 2.

code: select employee_id, first_name from employees where employee_id<105;
  
<img width="1918" height="880" alt="image" src="https://github.com/user-attachments/assets/5dbac28b-7fd3-432b-93a2-66896803dc4e" />

## How to connect to prod database as sys user from machine 2?
Step 1: Connect to prod database as sys user from machine 2.

code: sqlplus sys/oracle@prodtns as sysdba

<img width="974" height="1082" alt="image" src="https://github.com/user-attachments/assets/b700c300-a7d3-46fc-b3fe-ba103381001d" />

Step 2: Check which database is running in machine 2.

code: select name, log_mode from v$database;

<img width="1931" height="1073" alt="image" src="https://github.com/user-attachments/assets/04cf0797-725a-464d-b005-07d0d359fe06" />

Step 3: Check which database you have in machine 2.

code: cat /etc/oratab

<img width="964" height="1142" alt="image" src="https://github.com/user-attachments/assets/1ade93d3-57d3-4a28-8b9a-3aeb93b66765" />

[Note: This is only working because the listener is working in machine 1.]

## Can we connect to prod database from machine 2 is we stop the listener from machine 1?
Step 1: Stop the listener from machine 1 and try to connect as sys user in prod database from machine 2.

[In machine 1]

code: lsnrctl stop listener

[In machine 2]

code: sqlplus sys/oracle@prodtns as sysdba

<img width="1918" height="572" alt="image" src="https://github.com/user-attachments/assets/1a6ac3ef-a861-4a83-81b1-505ad4f26230" />

Step 2: Now start the listener from machine 1 and connect to sys user from machine 2.

[In machine 1]

code: lsnrctl start listener

[In machine 2]

code: sqlplus sys/oracle@prodtns as sysdba

<img width="1918" height="1025" alt="image" src="https://github.com/user-attachments/assets/905aa7f2-7530-4d8a-8422-a7e4dc36c3f6" />

[In machine 2]

code: select name, log_mode from v$database;

<img width="522" height="163" alt="image" src="https://github.com/user-attachments/assets/47de9d37-4007-4854-badc-a40a56087462" />

