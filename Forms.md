Resources:
https://docs.djangoproject.com/en/3.2/ref/models/querysets/
https://docs.djangoproject.com/en/3.2/ref/templates/builtins/
https://docs.djangoproject.com/en/3.2/ref/forms/widgets/
https://www.youtube.com/watch?v=uu98pqiUJU8

## NB Notes

https://docs.djangoproject.com/en/3.2/ref/models/querysets/#django.db.models.query.QuerySet.filter

1. Implement hard coded into form

import datetime

>>> Product.objects.filter(dateNew__lt=datetime.date(2021,9,22)).filter(dateNew_
_gt=datetime.date(2021,9,10))

D:\CSIR_Dev\Dennis_Ivy\venv\lib\site-packages\django\db\models\fields\__init__.p
y:1361: RuntimeWarning: DateTimeField Product.dateNew received a naive datetime
(2021-09-22 00:00:00) while time zone support is active.
  RuntimeWarning)
<QuerySet [<Product: Product object (1)>, <Product: Product object (2)>, <Produc
t: Product object (9)>, <Product: Product object (10)>, <Product: Product object
 (11)>]>
>>>

Other:
>>> Product.objects.filter(dateNew__year=2021)

>>> Product.objects.filter(title="server")

allProducts = Product.objects.all()


## Datepickers
https://www.geeksforgeeks.org/django-form-field-custom-widgets/
https://stackoverflow.com/questions/3367091/whats-the-cleanest-simplest-to-get-running-datepicker-in-django
https://webpedia.net/how-to-use-datepicker-in-django


## Export CSV:
https://www.etutorialspoint.com/index.php/256-django-export-model-data-to-csv


Review:
https://www.dataquest.io/blog/python-datetime-tutorial/
https://docs.djangoproject.com/en/3.2/ref/models/querysets/#django.db.models.query.QuerySet.filter



See lesson on forms for printing to terminal:
https://github.com/bbdev18/Django_2_Go/wiki/Lesson-2.11-User-Permissions-and-Authentication-(15-and-16)

https://simpleisbetterthancomplex.com/article/2017/08/19/how-to-render-django-form-manually.html

https://www.geeksforgeeks.org/booleanfield-django-forms/

https://www.geeksforgeeks.org/choicefield-django-forms/

https://stackoverflow.com/questions/18676156/how-to-properly-use-the-choices-field-option-in-django