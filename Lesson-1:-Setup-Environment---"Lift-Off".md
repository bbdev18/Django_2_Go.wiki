## Lesson 1: Setup Environment   "Lift Off"

0. Install django:
 
`pip install django`

1. In CMD prompt, check for:

`django-admin`

2. Go to file you want project to be stored, then create the project:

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

`python manage.py runserver`

4. Create a superuser/admin by first setting up the default sqlite database:

`python manage.py migrate`

Once you do this a new file called `db.sqlite3` should be added. This file is your default database.

And then create the supersuer/admin:

`python manage.py createsuperuser`



