# Architecture Part 2- DML SQL

## Understanding Architecture diagram of Oracle Database Part 2.

<img width="1836" height="797" alt="image" src="https://github.com/user-attachments/assets/6e69c783-c442-4a4a-8b40-872a8136660d" />

DML Query- Update employees set salary=15000 where employee_id= 101;

Since we are now understanding DML query, the process will be a little different from the previous DQL query. First of all, the process of going through Library Cache, Data Dictionary, and Optimizer will remain the same.  Now when the server process is in the Data File, it will search the data block, which contains the information of that employee whose employee_id is 102. Now that the data block will be copied and sent to the DB Buffer Cache. This data block is called a **clean block**. Now according to the query the salary should be updated to 15000, the updation of the value happens by deleting the old value and adding the new value which is 15000. The moment the data is changed inside the clean block, it will be known as **dirty block**.

The query statement will be readed into  Redo log Buffer Cache. Keep in minfd that the statemnts are not written in Redo log Buffer Cache in case of DQL query. But DDL, DMl statements are written in Redo log Buffer Cache. Right now we are taking the example of 1 user but in a banking system or an amazon system in a minute few lakhs trasnactions are stored in Redo log Buffer Cache. But remember this is a temporary storage space.

<img width="1268" height="633" alt="image" src="https://github.com/user-attachments/assets/a619c68c-c1d7-402e-9445-9f8cf4d524c2" />

<img width="1273" height="554" alt="image" src="https://github.com/user-attachments/assets/1854e72b-b1d5-4bdc-b388-7be883bc4d11" />

## Q. What is the disadvantage of Logical Area?
Ans: It is a digital space, so a temporary space. Here data can be lost if the power suddenly turns off.

## Q. What are the scenario when the statements that are in Redo log Buffer Cache are stored in RedoLog File?

Ans: 

1. Every 3 seconds automatically all statements that are written in RedoLog Buffer Cache will be written to RedoLog File. This is done by **LGWR process**, which has the job of writing all statement that are in RedoLog Buffer Cache to RedoLog File.

2. If 1/3 of RedoLog Buffer Cache is full then also the statements will be written in RedoLog File.

3. When fires commit statement. 

4. If the size of RedoLof Buffer Cache becomes 1Mb then also it will be written in RedoLog File. 

## Q. If 3 persons are writing queries using the same database at the same time, and only 1 user is commiting his queries how will the system identify which queries should be commited and saved into the RedoLog File. 

Ans: Since the databse started every nano second a number is generated which is called SCN (System Change Numner). The moment the user fires the commit statement then all the queries of the user gets this SCN number fixed in it's prefix. This is how the system understands when the queires are executed and commited.