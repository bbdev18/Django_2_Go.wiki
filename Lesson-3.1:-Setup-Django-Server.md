https://www.youtube.com/watch?v=Sa_kQheCnds
```

Setup django server
from domain get ip:
ssh root@198.58.119.183

# set hostname of server:

root@locahost:~# hostnamectl set-hostname django-server 
root@locahost:~# hostname 
django-server

# add ip address from server under localhost
root@locahost:~# nano /etc/hosts

127.0.0.1 locahost
198.58.119.183 django-server 

# add limited user
root@locahost:~# adduser coreyms
pwd: ######
name: xyz

# give user permissions for sudo
root@locahost:~# adduser coreyms sudo

# better to login to user:
ssh coreyms@198.58.119.183

# ssh key-based auth (-p) make entire tree of directory
coreyms@django-server:~$ mkdir -p ~/.ssh 


#local machine (~/ refers to home dir)
user:~$ ssh-keygen -b 4096
user:~$ scp ~/.ssh/id_rsa.pub coreyms@192.58.xx.xx:~/.ssh/authorized_keys

#django-server, update permissions (700 - rwe , 600 - rw )
coreyms@django-server:~$ sudo chmod 700 ~/.ssh/
coreyms@django-server:~$ sudo chmod 600 ~/.ssh/*

# now you can ssh without password:
ssh coreyms@198.58.119.183

# setup firewal
coreyms@django-server:~$ sudo apt-get install ufw
coreyms@django-server:~$ sudo ufw default allow outgoing
coreyms@django-server:~$ sudo ufw default deny incoming
coreyms@django-server:~$ sudo ufw allow ssh
# django-server port
coreyms@django-server:~$ sudo ufw allow 8000
coreyms@django-server:~$ sudo ufw enable
coreyms@django-server:~$ sudo ufw status

#local machine requirements from env and copy to django project
$ source Desktop/django-env/bin/activate
$ pip freeze
xxx
xxxx
xx

$ pip freeze > requirements.txt

# copy django project to server:
$ cd Desktop
$ scp -r django_proj coreyms@192.xx.xx.xx:~/

# install create virt env on server:
coreyms@django-server$ sudo apt-get install python3-pip
coreyms@django-server$ sudo apt-get install python3-venv
coreyms@django-server$ python3 -m venv django_project/venv
coreyms@django-server$ cd django_proj
coreyms@django-server/django_proj/$ source venv/bin/activate

# install requirements file
coreyms@django-server:/django_proj/$ pip install -r requirements.txt

# go to settings.py: include hosts

ALLOWED_HOSTS ['198.xx.xx.xx']

# static in settings.py

above STATIC_URL:

STATIC_ROOT = os.path.join(BASE_DIR, 'static)
coreyms@django-server:/django_proj/$ python manage.py collecstatic

# runserver
coreyms@django-server:/django_proj/$ python manage.py runserver 0.0.0.0:8000

# setup apache
coreyms@django-server$ sudo apt-get install apache2
coreyms@django-server$ sudo apt-get install libapache2-mod-wsgi-py3
coreyms@django-server$ cd /etc/apache2/sites-available
coreyms@django-server:/etc/apache2/sites-available$ sudo cp 000-default.conf django_proj.conf
 
coreyms@django-server:/etc/apache2/sites-available$ sudo nano django_proj.conf:
Before end of
</VirtualHost>

Add rules:
Alias /static /home/coreyms/django_proj/static 

Add permission:
<Directory /home/coreyms/django_proj/static >
           Require all granted </Directory>

Add rules:
Alias /media /home/coreyms/django_proj/media 

Add permission:
<Directory /home/coreyms/django_proj/media >
           Require all granted </Directory>
		   
<Directory /home/coreyms/django_proj/django_proj>
	<Files wsgi.py>
		Require all granted
	</Files>
</Directory>		 

WSGISciptAlisa / /home/coreyms/django_proj/django_proj/wsgi.py
WSGIDaemonProcess django_app python-path=/home/coreyms/django_proj python-home=/home/coreyms/django_proj/venv/
WSGIProcessGroup django_app 

# enable site in apache
coreyms@django-server$ sudo a2ensite django_project.conf 
coreyms@django-server$ sudo a2dissite 000-default.conf

# give apache access (as group owner :www-data to database and other things
coreyms@django-server$ sudo chown :www-data django_proj/db.sqlite3
coreyms@django-server$ sudo chmod 664 :www-data django_proj/db.sqlite3

coreyms@django-server$ sudo chown :www-data django_proj/
coreyms@django-server$ sudo chown -R :www-data django_proj/media
coreyms@django-server$ sudo chmod -R 775 :www-data django_proj/media
coreyms@django-server$ sudo touch /etc/config.json
coreyms@django-server$ sudo nano django_proj/django_proj/settings.py 
get the SECRET KEY and put in the config.json
coreyms@django-server$ sudo nano /etc/config.json 
{
	"SECRET_KEY": "asdlhaslk;fhalf;h",
	"EMAIL_USER": "",
	"EMAIL_PASS": ""
} 

coreyms@django-server$ sudo nano django_proj/django_proj/settings.py 

#at top
import json 
#load in config file

with open('etc/config.josn) as config_file:
     config = json.load(config_file)
	 
...

# python saves json as dictionary
SECRET_KEY = config['SECRET_KEY']
DEBUG = False

...

#at bottm

EMAIL_HOST_USER = os.environ.get('EMAIL_USER') -> config,get('EMAIL_USER')
EMAIL_HOST_PASSWORD = os.environ.get('EMAIL_PASS') -> config,get('EMAIL_PASS')

# disallow port 8000
coreyms@django-server$ sudo ufw delete allow 8000
coreyms@django-server$ sudo ufw allow http/tcp
coreyms@django-server$ sudo service apache2 restart
coreyms@django-server$ sudo touch /etc/config.json

# parent directiory doesnt have write permisionss
coreyms@django-server$ sudo chmod 775 django_proj
```