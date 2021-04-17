# Debugging

pip install ipdb

Place in your code anywhere:

```python
import ipdb
ipdb.set_trace()
```

To do next line: n

To continue to next execution: c

To jump to line: j <line_number>

To print a variable: p <variable_name>

```
xxx@xxxx MINGW64 /x/xxx/x/xxx (main)
$ python -i -m ipdb manage.py runserver

```

## References

django debugging

https://www.bedjango.com/blog/how-debug-django-useful-tips/

https://mike.tig.as/blog/2010/09/14/pdb/

https://stackoverflow.com/questions/1118183/how-to-debug-in-django-the-good-way

https://www.conducto.com/blog/debug-python-from-the-shell-with-ipdb
