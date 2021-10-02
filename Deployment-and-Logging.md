# Deployment Tips

Dennis Ivy

References:
https://django.readthedocs.io/en/stable/howto/deployment/checklist.html
https://www.webforefront.com/django/configuredjangosettings.html
https://www.tek-tools.com/cloud/best-practices-and-tips-for-django-logging

# How to Log

```
python manage.py runserver | tee log.txt
python manage.py runserver > log.txt 2>&1
python manage.py runserver >> log.txt 2>&1

python manage.py runserver | tee log.txt 2>&1

python manage.py runserver | tee >> log.txt 2>&1

python manage.py runserver >> log.txt 2>&1 | cat log.txt

Runs in background
python manage.py runserver >> log.txt 2>&1 &

(linuxenv) orion@BBARSCH-NB1:/mnt/d/CSIR_Dev/Dennis_IVY/djangotry$ for((i=0;i>=0;i++))
> do
> cat log.txt
> sleep 1
> done
```

References:
https://django.readthedocs.io/en/stable/topics/logging.html
https://www.agiliq.com/blog/2017/12/configure-django-log-exceptions-production/
https://github.com/django/django/blob/1.11.7/django/core/handlers/exception.py#L124