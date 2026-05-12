# Architecture

## 1. As a DBA, what do you understand by Database Architecture?

<img width="1762" height="729" alt="image" src="https://github.com/user-attachments/assets/0644692e-5245-463e-94cd-de09cabbd091" />

Ans: Oracle Database architecture is divided into 2 parts memory and physical files. Memory consists of instance which is divided into 2 parts: the SGA or Logical Area and the background process. 

Instance:-

  SGA: Share Pool, DB Buffer Cache, Java Pool, Stream Pool, Large Pool, Redo Log Buffer Cache. Share Pool includes: Data Dictonary, Library Cache, Optimiser.

  Background Process: SMON, PMON, DBWn, CKPT, LGWR, ARC

Physical file:-
 
 1. Data File
 
 2. Control File

 3. Redo Log file

## 2. What are the components of PGA?

Ans: PGA (Program Global Area) is a private memory area allocated for each server process.

Components of PGA:

**1. Session Memory**

Stores session variables and session information.

**2. SQL Area**

Stores bind variables and runtime information of SQL.

**3. SQL Work Area**

Used for sorting, hashing, bitmap merge, etc.

**4. Stack Space**

Stores process execution variables.

PGA is private to a process, unlike SGA which is shared.
 
## 3. What is SMON? 

Ans: SMON or System Monitor Process is a background process, responsible for instance recovery after failure or crash of database.

## 4. What is the general size of a data block?
## 5. If a data block is of 8kb, then what will be the maximum size of its datafile, both small and big datafile?
## 6. Difference between small size tablespace and big size tablespace?
## 7. What is the maximum number of data files in a tablespace?
## 8. What is the default maximum number of data files in a tablespace?
## 9. What is log writer (LGWR)?
## 10. What is CKPT?
## 11. What are the types of CKPT?
## 12. Difference between Full Checkpoint and Incremental Checkpoint?
