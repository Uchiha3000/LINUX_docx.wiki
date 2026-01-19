# Architecture Part 18

## Smon and Pmon

**Smon-** System Monitor is a mandatory background process. It is responsible for instance recovery and database consistency.

Pmon- Process Monitor it cleans up failed user process and release system resources or refreeze user resources.

## How to find out how many process are running in our database.
code: ps -ef | grep prod

This shows how many processes are running in prod database.

## 