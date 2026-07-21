# FLASHBACK

## What is Flashback?

**Ans:** It is an oracle feature, that helps us to go to a previous state of data or database. It does that with the help of flashback logs and restore point.

## What are the types of Flashback?

**Ans:** There are three types of flashback:-

1. Transactional level Flashback
2. Database level Flashback
3. Table level Flashback

## How to turn on flash back?

Step 1: Take the Db to mount state.

code:
```
startup mount
```

Step 2: Turn on flash back mode.

code:
```
alter database flashback on;
```

Step 3: Now take the database to open mode.

code:
```
alter database open;
```

Step 4: Check if flashback is turned on or not.

code:
```
select flashback_on from v$database;
```

<img width="877" height="1041" alt="image" src="https://github.com/user-attachments/assets/e15b292c-c6e2-407d-810f-94486dd06721" />

## Show table level flasback

Step 1: 
