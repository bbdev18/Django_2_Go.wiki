# Lesson A5: End/Stop Server/Session & Check users logged in 

https://www.codegrepper.com/code-examples/shell/how+to+end+session+in+django

https://stackoverflow.com/questions/3148703/how-can-i-kick-off-a-user-who-has-logged-in-in-django

https://docs.djangoproject.com/en/3.2/ref/django-admin/#django-admin-flush

https://stackoverflow.com/questions/6656708/most-optimized-way-to-delete-all-sessions-for-a-specific-user-in-django

https://stackoverflow.com/questions/27066366/django-development-server-how-to-stop-it-when-it-run-in-background

Stop Apache Server:
```
apachectl -k stop

apachectl -k graceful-stop
```

Stop Django Server:
```
[root@dirisa-dbsvr ~]# ps auxw | grep runserver
root     27790  0.0  0.0 103308   868 pts/1    S+   12:48   0:00 grep runserver
[root@dirisa-dbsvr ~]#
pkill -f runserver
```
