# Architecture Part 7

## Q. What does the system01.dbf contain?
Ans: In system01.dbf of Data File we store Data Dictionary data physically.

## Q. What do we store of sysaux01.dbf in Data File?
Ans: In sysaux01.dbf in Data File we store hourly snapshot of Database.

## Q. What do we store of undo01.dbf in Data File?
Ans: Every time we do a transaction, the old values are stored in undo01.dbf. So that when every time we rollback the old values are taken from undo01.dbf and pasted in the original location. Now if we commit then the values stored in the undo01.dbf will be deleted.

## Q. What is the use of temp01.dbf in Data File?
Ans: Whenever we do some sorting or calculation or having clause in query if the PGA doesn't have any space then we use temp01.dbf. It is a temporary file.

## Q. What do we store of user01.dbf in Data File?
Ans: Whatever a user makes table or stores record in that table, that table and record information are stored in user01.dbf file. Even if a user makes a new user, the new user data is stored in it.

## Q. In depth understanding of physical and logical in Database Architecture?
Ans: 

OS Data Block: At the end of the day computer only understands binary language. When  we install OS, we also create OS Data block. It manages tracks and sectors. It is a physical block. 

Oracle Data Block: In hierarchy Oracle Data Block goes above OS Data Block. It is a logical data block that Oracle created it self to store its data because it doesn't want to store its data in OS Data Block.