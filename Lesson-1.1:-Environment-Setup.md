## Lesson 1: Setup Environment   "Lift Off"

We will be using Windows 10 and the Powershell to setup the Django environment. We are assuming you have Python 3.6 and later installed.

Go to your terminal and install Django using the following steps:

0. Install django:
 
`pip install django`

![image](https://user-images.githubusercontent.com/63326895/111279934-e7833a80-8643-11eb-9f68-34ae32d8520c.png)

1. Check now that django is installed by entering the following in PowerShell:

`django-admin`

You should

2. Go to folder location you want project to be stored, then create the project by entering the following code:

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

We only going to be using the `urls.py` and `settings.py` files for now to get started!

3. Start the server now with:

`python .\manage.py runserver`

It should look something like this:

![image](https://user-images.githubusercontent.com/63326895/111281315-780e4a80-8645-11eb-87c1-e9e313d4d8f6.png)


Now go to your browser and enter the following IP address `http://127.0.0.1:8000/` or `localhost:8000/` and you should see the following:

![image](https://user-images.githubusercontent.com/63326895/111280779-e30b5180-8644-11eb-8e85-02bdefce0735.png)

> Note in the command line you use `python manage.py runserver` but in the PowerShell there is `.\` required before manage.py.


4. Create a superuser/admin by first setting up the default sqlite database:

`python .\manage.py migrate`

Once you do this a new file called `db.sqlite3` should be added. This file is your default database.

And then create the supersuer/admin:

`python .\manage.py createsuperuser`



