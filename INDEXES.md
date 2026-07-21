# INDEXES

Suppose in a book you are trying to find a chapter; we go to the index or contents of the book to find the chapter name and page number so that we can easily find it. If there was no index in the book we would have to search the whole book to look for that particular chapter. Similarly, when doing a query without index the server process will have to search the whole tabe for that particular column in the table. With the help of an index, this process will take much less time as instead of searching the whole table, the process will search the index and bring that particular record. 

_**Index is set on specific column of a table.**_

## What are the types of index?

**Ans:** There are two types of indexes: **Bitmap** and **B-tree**.

## What is the difference between B-tree and Bitmap indexes?

**Ans:**

|B-tree|Bitmap|
|------|------|
|It is used for high cardinality. Which means it is used for unique values.|It is used for low cardinality. Which means it is used for duplicate values.
|For exmaple- Mobile number, gmail, empid, addhaar number.| For example-Gender, Name, Location.|

##  How to create a index?

Step 1: