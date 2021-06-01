# Creating Apps
If you were able to get through lesson 1 then you have a good idea about how to create a basic Django website. Now we are going to go into more detailed aspects of Django. For that we need to create Apps. 

## What are Apps?

Apps are like sub projects of you main project. It is THE way to develop Django websites effectively. We will also look at something called the `Double folder` structure.

## Let's get started!
So we are going to follow a similar strategy to what was done in lesson 1, with a few changes.

We will be using Windows 10 and the Powershell (PS) to setup the Django environment. We are assuming you have Python 3.6 and later installed.

Go to your terminal and install Django using the following steps:

0. Install django:
 
`pip install django`

1. Check now that django is installed by entering the following in PS:

`django-admin`

2. In PS go to folder location you want project to be stored, then create the project by entering the following code:

`django-admin startproject projname`

This will create the following folder structure:

```python
.../projname/
- manage.py

- projname/

  - wsgi.py

  - urls.py

  - settings.py

  - asgi.py
```

3. Start the server now by entering the following in your PS:

`python .\manage.py runserver`

> Note in the windows command line prompt you use `python manage.py runserver` but in PS there is `.\` required before manage.py.

4. Create a superuser/admin by first setting up the default sqlite database by entering the following in your PS:

`python .\manage.py migrate`

Once you do this a new file called `db.sqlite3` should be added. This file is your default database.

And then create the supersuer/admin by entering the following:

`python .\manage.py createsuperuser`

5. Now we are going create an app called `accounts`:

`python manage.py startapp accounts`

6. Tell the project about new app in settings.py add the following: 

```python INSTALLED_APPS =
[... 'accounts',]
```

***





