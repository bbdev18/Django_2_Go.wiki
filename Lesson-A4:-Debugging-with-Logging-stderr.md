# Logging

For example in settings.py
```python
import os
import sys

# Build paths inside the project like this: os.path.join(BASE_DIR, ...)
BASE_DIR = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
sys.stderr.write("\n\n!!!Hello_Debug"+str(BASE_DIR))

```


# Debugging

pip install ipdb

Place in your code anywhere:

```python
import ipdb
ipdb.set_trace()
```

w(here): Print a stack trace, with the most recent frame at the bottom.

s(tep):Execute the current line, stop at the first possible occasion

n(ext):Continue execution until the next line in the current function is reached or it returns.

r(eturn): Continue execution until the current function returns.

c(ont(inue)):Continue execution, only stop when a breakpoint is encountered.

q(quit terminal - type `exit()` )

```
xxx@xxxx MINGW64 /x/xxx/x/xxx (main)
$ python -i -m ipdb manage.py runserver


# Manual Logging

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

```

## References

django debugging

Conditional Break_point: https://stackoverflow.com/questions/25275410/conditional-breakpoint-using-pdb/55159862#55159862

https://www.bedjango.com/blog/how-debug-django-useful-tips/

https://mike.tig.as/blog/2010/09/14/pdb/

https://stackoverflow.com/questions/1118183/how-to-debug-in-django-the-good-way

https://www.conducto.com/blog/debug-python-from-the-shell-with-ipdb
