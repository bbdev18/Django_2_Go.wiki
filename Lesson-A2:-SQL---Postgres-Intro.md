# Introduction to Using Postgres SQL with Django

##  System Specifications

Windows 10

Django: 3.6+

Python: 3.6+

## Import a Postgres SQL Databaseup Procedure

 - Watch this video to install postgres: [[https://www.youtube.com/watch?v=3HPq12w-dww
|Postgres with PgAdmin Setup in Windows for Django]]
  - In Windows search for SQL Shell
  - Enter 5 times then password (‘user’) put in what you chose when you installed postgres
  - Either create a new DB here (Test_DB) or in PgAdmin (Pending create a new DB)
  - List all DB's: `\l`
  - Connect to the new DB: `\c Test_DB`

## Create Database
```
postgres=# CREATE DATABASE mar30;
CREATE DATABASE
postgres=#
```

Example of shell:

```
Server [localhost]:
Database [postgres]:
Port [5432]:
Username [postgres]:
Password for user postgres:
psql (13.1)
WARNING: Console code page (437) differs from Windows code page (1252)
         8-bit characters might not work correctly. See psql reference
         page "Notes for Windows users" for details.
Type "help" for help.

postgres=# \l
                                                 List of databases
     Name     |  Owner   | Encoding |          Collate          |           Ctype           |   Access privileges
--------------+----------+----------+---------------------------+---------------------------+-----------------------
 DEMO_Test_DB | postgres | UTF8     | English_South Africa.1252 | English_South Africa.1252 |
 postgres     | postgres | UTF8     | English_South Africa.1252 | English_South Africa.1252 |
 template0    | postgres | UTF8     | English_South Africa.1252 | English_South Africa.1252 | =c/postgres          +
              |          |          |                           |                           | postgres=CTc/postgres
 template1    | postgres | UTF8     | English_South Africa.1252 | English_South Africa.1252 | =c/postgres          +
              |          |          |                           |                           | postgres=CTc/postgres
(4 rows)


postgres=# \c DEMO_Test_DB
You are now connected to database "DEMO_Test_DB" as user "postgres".
DEMO_Test_DB=#


```

## Import Postgres SQL Database

Steps
 - Find location of .sql database and port it: `\i ‘/FileLocation/.sql’`

Example:

```
postgres=# \c mar30
You are now connected to database "mar30" as user "postgres".
mar30=# \i 'D:/foldername/filename.sql'
SET
```

## References

https://www.guru99.com/postgresql-create-database.html