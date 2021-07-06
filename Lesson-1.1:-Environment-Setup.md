## Lesson 1: Environment Setup

We will be using Windows 10 and the Powershell (PS) to setup the Django environment. We are assuming you have Python 3.6 and later installed.

Go to your terminal and install Django using the following steps:

0. Install django:
 
`pip install django`

![image](https://user-images.githubusercontent.com/63326895/111279934-e7833a80-8643-11eb-9f68-34ae32d8520c.png)

1. Check now that django is installed by entering the following in PS:

`django-admin`

You should see the following if everything was installed correctly:

![image](https://user-images.githubusercontent.com/63326895/111444562-2af8aa00-8713-11eb-864d-b8941154e5d4.png)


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

We are only going to be using the `urls.py` and `settings.py` files for now to get started!

3. Start the server now by entering the following in your PS:

`python .\manage.py runserver`

Side note:

If you want a specific port use: `python manage.py runserver 80`

Further side note, if you want any IP address (or unique one):

`sudo python manage.py runserver 0.0.0.0:80`

and in `settings.py`

`ALLOWED_HOSTS = ['*']`

See this reference:

https://www.quora.com/How-can-I-change-the-default-Django-address-127-0-0-1-8080-to-my-own-IP-address

It should look something like this:

![image](https://user-images.githubusercontent.com/63326895/111446362-fbe33800-8714-11eb-90e0-8007810857da.png)

Now go to your browser and enter the following IP address `http://127.0.0.1:8000/` or `localhost:8000/` and you should see the following:

![image](https://user-images.githubusercontent.com/63326895/111280779-e30b5180-8644-11eb-8e85-02bdefce0735.png)

> Note in the windows command line prompt you use `python manage.py runserver` but in PS there is `.\` required before manage.py.

4. Create a superuser/admin by first setting up the default sqlite database by entering the following in your PS:

`python .\manage.py migrate`

Once you do this a new file called `db.sqlite3` should be added. This file is your default database, note you do not need to do `makemigrations` yet.

And then create the supersuer/admin by entering the following:

`python .\manage.py createsuperuser`


***

That is all for this lesson you Django environment is now setup. On to the next lesson: [Lesson 1.2: URL & Views](https://github.com/bbdev18/Django_2_Go/wiki/Lesson-1.2:-URL-&-Views)




