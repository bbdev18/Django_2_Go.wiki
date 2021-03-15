## Lesson 1: Setup Environment   "Lift Off"

0. Install django:
 
`pip install django`

1. In CMD prompt, check for:

`django-admin`

2. Go to file you want project to be stored, then create the project:

`django-admin startproject projname`

This will create the following folder structure:

```
projname:
- manage.py

- projname:

  - wsgi.py

  - urls.py

  - settings.py

  - asgi.py
```

We only going to be using `urls.py` for now to get started!

3. Start server now with:

`python manage.py runserver`

4. Create a superuser/admin:

`python manage.py migrate`

`python manage.py createsuperuser`



