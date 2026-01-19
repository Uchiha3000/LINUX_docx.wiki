# Architecture Part 18

## Smon and Pmon

**Smon-** System Monitor is a mandatory background process. It is responsible for instance recovery and database consistency. Database will not run unless this process runs.

**Pmon-** Process Monitor it cleans up failed user process and release system resources or refreeze user resources. For example when a user connect a server process is generated, PGA is allocated, but suddenly the users abruptly leaves in the middle of process maybe due to some network problem, electricity problem, hardware issue, session issue, application issue, etc. So the resources that were allocated for this user like PGA, basically all the resources that the user was using. Now all this process and resources clean up responsibility falls on PMON, when a users suddenly or abruptly or accidentally logged out. This is done to prevent wastage of resources or memory because they could remain utilized for other users, because of one users faulty log off.

## How to find out how many process are running in our database.
code: ps -ef | grep prod

This shows how many processes are running in prod database. Also not that background process starts with no mount stage.

**If you want to search for background process for any other database then simply replace prod with the database name.**

**code:** ps -ef | grep {database name}

## 