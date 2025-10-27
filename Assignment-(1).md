## 1.Find your current path 
code: pwd

<img width="382" height="107" alt="image" src="https://github.com/user-attachments/assets/6bde62b4-285d-455e-ab32-6b3bd2392633" />

## 2.By entering one command change your path to “/”
code: cd ../..

<img width="441" height="91" alt="image" src="https://github.com/user-attachments/assets/1118f515-a7fd-47a3-b038-62fcd20e8394" />

## 3.Again change your path to “/home/ec2-user”
code: cd

<img width="347" height="86" alt="image" src="https://github.com/user-attachments/assets/48ecaf7a-f4cb-4b52-bfbd-2cb776e04516" />

## 4.Create a directory with your first name 
code: mkdir Akash

<img width="935" height="198" alt="image" src="https://github.com/user-attachments/assets/d92ce811-ba24-4332-a07d-c26eafa14254" />

##  5. Create a directory along with sub directory( Parent Directory : "your last name" sub directory: "sha" )
code: mkdir -p Dey/sha

<img width="509" height="149" alt="image" src="https://github.com/user-attachments/assets/d056c12c-44d8-4946-855c-9da0c4480aff" />

##  6.Long list all directory and files with hidden directory & files
code: ls -al
 
<img width="923" height="733" alt="image" src="https://github.com/user-attachments/assets/2c661c7a-96a7-41d6-9cf9-ad1f21506be0" />
<img width="825" height="1084" alt="image" src="https://github.com/user-attachments/assets/20c4b0fe-1f85-4248-8315-d9f58bfab122" />

## 7.Long list in reverse order 
code: ls -rl

<img width="660" height="934" alt="image" src="https://github.com/user-attachments/assets/9df77ba9-e8a5-4169-ab42-11190f85ead7" />

## 8.Redirect long list of / mount point to your "first name" directory which you had created with a file name "mylist". 
code: ls -l / > Akash/mylist

<img width="678" height="1045" alt="image" src="https://github.com/user-attachments/assets/938ad364-a326-4140-87ef-ea148279f033" />

## 9.Copy "mylist" to "mynewlist"
code: cp Akash/mylist Akash/mynewlist

<img width="739" height="248" alt="image" src="https://github.com/user-attachments/assets/a4e46f81-70f9-4f0e-9b0f-71f1142419f6" />

## 10.Rename "mylist" to "mylist.old" 
code: cp Akash/mylist Akash/mylist.old

<img width="680" height="25" alt="image" src="https://github.com/user-attachments/assets/f771b5fc-5862-46aa-8b2e-87bfcd465238" />

<img width="665" height="190" alt="image" src="https://github.com/user-attachments/assets/8cffd75f-cbe9-4d79-afe4-79d0b591f1cf" />

## 11.Create a new directory with your last name and a sub directory <your location> under ec2-user directory (Using single command) 
code: mkdir -p dey/kolkata

<img width="580" height="134" alt="image" src="https://github.com/user-attachments/assets/3cb86bcf-4f36-4430-9243-d3117313a13a" />

## 12.Copy "first name" directory to "last name"/"your location" directory
code: cp -r Akash dey/kolkata

<img width="573" height="129" alt="image" src="https://github.com/user-attachments/assets/6007c332-2791-4e5b-be6f-b3ee2281ad6f" />

## 13.Delete "first name" directory from ec2-user directory
code: rm -r Akash

<img width="702" height="899" alt="image" src="https://github.com/user-attachments/assets/f283b345-a48e-42c1-b171-ac692e070238" />

## 14.Redirect the output of calendar 2025 to  "mynewlist" keeping all previous contain of the file "mynewlist"
code: cal 2025 >> mynewlist

<img width="687" height="719" alt="image" src="https://github.com/user-attachments/assets/b11ca25a-d491-41a9-9fad-f35c54f5f689" />

##  15.Rename "your location" directory to <your first name>
code: mv dey/kolkata dey/Akash 

<img width="614" height="117" alt="image" src="https://github.com/user-attachments/assets/099dd1c1-9986-4743-9832-d1b3c1b1cfa1" />

## 16. Move "your first name" directory to ec2-user directory 
code: mv dey/Akash ec2-user
<img width="546" height="86" alt="image" src="https://github.com/user-attachments/assets/6eb14b80-5ac4-401e-aac9-bb1be2f0cbda" />

##  17. Create a file "my commands" inside <last name> directory and type all the commands that you had learned till date
code: cat > dey/myCommands
<img width="547" height="44" alt="image" src="https://github.com/user-attachments/assets/fef66aea-63f4-4105-824e-93673532f746" />
<img width="539" height="1083" alt="image" src="https://github.com/user-attachments/assets/97303646-dc16-4c70-896d-b96c3b392806" />

<img width="721" height="1117" alt="image" src="https://github.com/user-attachments/assets/aa053953-a27b-4e17-b359-cd7af77f63d2" />


## 18. Append current date to the above file
code: date >> dey/myCommands

<img width="692" height="1115" alt="image" src="https://github.com/user-attachments/assets/40111ac9-7120-49f5-8587-ef86c3310238" />
<img width="530" height="200" alt="image" src="https://github.com/user-attachments/assets/3c2d6e6c-069e-44f5-9698-7df0f9f28e6b" />

## 19. Create a 0byte sized file inside last name  directory 
code: touch dey/empty

<img width="603" height="47" alt="image" src="https://github.com/user-attachments/assets/5e70377e-cd58-4607-89c3-9cda4586d514" />
<img width="629" height="137" alt="image" src="https://github.com/user-attachments/assets/eb412664-6498-4e35-ac5c-cc170cd1cf32" />

## 20. Move last name directory into your first name directory inside ec2-user
code: mv dey ec2-user/Akash/

<img width="649" height="497" alt="image" src="https://github.com/user-attachments/assets/6b9dd507-9118-463b-ab19-d0fb628ae942" />

<img width="591" height="265" alt="image" src="https://github.com/user-attachments/assets/a2fef670-95da-4ea2-b78e-04effb18bcee" />

