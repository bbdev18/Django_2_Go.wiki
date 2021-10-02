# Issues

```
(penv) [chpc@Users2 protea_database]$ python manage.py migrate --fake chpc 0024_auto_20210922_1045
Couldn't find slack token.
Operations to perform:
  Target specific migration: 0024_auto_20210922_1045, from chpc
Running migrations:
  Applying chpc.0024_auto_20210922_1045... FAKED
(penv) [chpc@Users2 protea_database]$ python manage.py migrate
Couldn't find slack token.
Operations to perform:
  Apply all migrations: admin, allocation, auth, chpc, contenttypes, helpdesk, meeting, pbs_logs, reports, sessions, sites
Running migrations:
  Applying chpc.0025_person_popia_appr... OK
(penv) [chpc@Users2 protea_database]$
```