# CRM Project

Link for Dennis Ivy Youtube Crashcourse: 

[Link](https://www.youtube.com/watch?v=xv_bwpA_aEA&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO)

## Lesson 1 - Setup of django

-1 Optionally create a virtual environment in your desired venv directory:

`python -m venv chpc01`

0. Install django:
 
`pip install django`

1. In CMD prompt, check for:

`django-admin`

2. Go to file you want project to be stored, then create the project:

`django-admin startproject crm02`

3. Start server now with:

`python manage.py runserver`

4. Create a app:

`python manage.py startapp accounts`

5. Tell project about new app:

- In settings.py under INSTALLED_APPS =

`[... 'accounts',]`

