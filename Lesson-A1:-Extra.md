# Django Shell

## Useful Commands

Clear Cache:

`python ./manage.py collectstatic`


## Import CSV and Display Content

References: 
https://abhishekchhibber.com/2017/03/01/django-importing-a-csv-file-to-database-models/
https://simpleisbetterthancomplex.com/tutorial/2018/04/03/how-to-integrate-highcharts-js-with-django.html

models.py

```python
class Country(models.Model):
  country = models.CharField(max_length=100)
  continent = models.CharField(max_length=100)

  class Meta:
          ordering = ('country',) # helps in alphabetical listing. Sould be a tuple

  def __str__(self):
    return self.country+" : "+self.continent



class News(models.Model):
    news_title = models.CharField(max_length=200)
    news_link = models.CharField(max_length=100)
    news_date = models.DateField()
    news_country = models.ManyToManyField(Country)  

    def __str__(self):
        return self.news_title

```

Add these to admin.py:

```python
from .models import *

# Register your models here.
admin.site.register(Country)
admin.site.register(News)
```

Import csv:

```
Country,Continent
Afghanistan,Asia
Albania,Europe
Algeria,Africa
Andorra,Europe
Angola,Africa
Argentina,South America
Armenia,Asia
```

```python
>>> import csv
>>> import os
>>> path =  "C:\\...." # Set path of new directory here
>>> os.chdir(path) # changes the directory
>>> from appname.models import Country # imports the model
>>> with open('countries_continents.csv') as csvfile:
...     reader = csv.DictReader(csvfile)
...     for row in reader:
...             p = Country(country=row['Country'], continent=row['Continent'])
...             p.save()
...
>>>
>>> exit()
```

Go to `python manage.py shell`
```python
from appname.models import *

country = Country.objects.all()
print(country.first())
country2 = Country.objects.get(id=2)

country = Country.objects.filter(category="Continent")
country = Country.objects.filter(category="Continent", name="Asia")


```

