# Architecture Part 3

## Q. Difference between Shared Global Area (SGA) and Program Global Area (PGA).
Ans: 

SGA contains login information, session variable, bind variable and whatever SQL we have written is stored in the SQL area along with hash value.

PGA is also  part of logical area. PGA will store all the login information and  session memory, which contains session variable, bind variable, SQL execution environment and work area.

## Q. What is session variable?

Ans: For example in a webpage we are filling out our contact details, after submitting them we are redirected to a new page and we see all the previous page details are there in the new page too. So whatever information we typed in previous page appear in the next page too because the information from the previous page is stored into a session variable in the background. 

## Q. What is work area or whose work area or why does PGA need it?
Ans: The work area is for PGA. Lets say 100 users data block are in DB Buffer Cache and suddenly we need to sort a table with millions rows. DB Buffer Cache can't possible handle this sort of calculation or sorting, so it gets redirected to PGA work area to do the calculations. If the area in PGA space is not enough because of it's limited space, then it will get redirected to a temporary file in Data file. Just remember any sort of calculations are done in PGA area.

## Q. What is the use of PGA?
Ans: PGA is used by the sever process for any sort of calculation or sorting in the query. 

## Q. Disadvantages of small PGA space and big PGA space for every user.
Ans: If the PGA space is small for every user then the server will get slowed down. 
If the PGA space gets bigger then there is no disadvantages, it should work properly and there should be no lagging, but **remember SGA shouldn't be small**.  The space should be divided like this 80% SGA and 20% PGA. Every individual gets their own PGA space unlike the SGA where users are in a shared space.

## Q. Does a SGA space shrink?
Ans: A SGA space does not physically shrink. Since SGA is a shared area, each user's space will be limited if there are 100 or 200 people present. 

## Q. What is hard parsing & soft parsing?
Ans: 

When the server process picks up a query it parses it and hash code is generated which is then stored in a SQL area in Library Cache. Suppose the same query was run a few hours ago then the same hash code should be generated, so if both hash value matches then the same execution plan that was made by the Optimizer for the previous query will be executed again. So the syntax check of the Library Cache and the semantic check of the Data Dictionary will be skipped. This is called soft parsing.

Hard Parsing the normal process where a users query is parsed and hash code are made after that. Than they go through the same the same check of Library Cache and Data Dictionary finally leading to the Optimizer where multiple plans are made and the best plan  is chosen. For the full process check out _Architecture 1 page_.

