# FLASHBACK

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
