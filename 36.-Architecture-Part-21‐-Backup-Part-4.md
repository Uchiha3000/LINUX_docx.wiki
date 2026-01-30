# Incomplete restoration of database

Lets take an example in a company database there is a transaction table that is purged at 7:30pm i.e. the table can't be brought back. Now if we normally restore the database normally it will restore till the current moment from the backup. Using archive logs it will restore till the current moment and all its scenarios. Now we will restore the database that was at 7:15pm because at that time the table was still in database and not deleted. 
