1. To view `BASE_DIR`:

```python
>>> from django.conf import settings
>>> print(settings.BASE_DIR)
/home/user/Documents/Django/June302021
```

2. Get Last Login: 

https://stackoverflow.com/questions/11352495/get-last-login-time-for-a-certain-user-django

```
user = User.objects.get(username='user1')
last_login = user.last_login
```

https://tutorial.djangogirls.org/en/django_orm/

https://www.codementor.io/@overiq/basics-of-django-orm-cwamhcerp

3. Migrations

python manage.py showmigrations 