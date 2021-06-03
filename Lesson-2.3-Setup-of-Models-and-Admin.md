# Lesson 2.3 Setup of Models and Admin

1. Go to `accounts/models.py` and add update the file with the following:

```python

from django.db import models

# Create your models here.
class Customer(models.Model):
	name = models.CharField(max_length=200, null=True)
	phone = models.CharField(max_length=200, null=True)
	email = models.CharField(max_length=200, null=True)
	date_creatd = models.DateTimeField(auto_now_add=True, null=True)

	def __str__(self):
		return self.name


```

2. Now go to `accounts/admin.py` and update the file with:

```python
from .models import *

admin.site.register(Customer)
```

3. Now run:

`python manage.py makemigrations`

Then

`python manage.py migrate`

> Now check the /admin page and see if you have the `Customer` table created.

4. We can add now add a `Products` and an `Order` class `Customer` class:

```python
class Product(models.Model):

	CATEGORY = (
	('Indoor','Indoor'),
	('Outdoor','Outdoor'),
	)
	name = models.CharField(max_length=200, null=True)
	price = models.FloatField(null=True)
	category = models.CharField(max_length=200, null=True,choices=CATEGORY)
        description = models.CharField(max_length=200, null=True, blank=True)
	date_created = models.DateTimeField(auto_now_add=True, null=True)

	def __str__(self):
		return self.name


class Order(models.Model):
	#customer
	#product
	STATUS = (
		('Pending','Pending'),
		('Out for delivery','Out for delivery'),
		('Delivered','Delivered'),
		)
	
	date_creatd = models.DateTimeField(auto_now_add=True, null=True)
	status = models.CharField(max_length=200, null=True,choices=STATUS)

	def __str__(self):
		return self.name

```

5. Now go to `accounts/admin.py` and update the file with:

```python
admin.site.register(Product)
admin.site.register(Order)
```

6. Now run:

`python manage.py makemigrations`

Then

`python manage.py migrate`

> Now check the /admin page and see if you have the `Products` and `Order` tables have been created.


***

> That is all for this lesson! Well done!!!