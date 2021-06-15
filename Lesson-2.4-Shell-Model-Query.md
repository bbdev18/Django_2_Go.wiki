# Lesson 2.4 Shell Model Query

Query sets to the database:

https://docs.djangoproject.com/en/3.1/ref/models/querysets/

`variable = ModelName.ModelObjAtt.Method`

`queryset = Customer.objects.all() -> .get() .filter() .exclude()`

1. go to the command line and run python manage.py shell

Need an import:
`from accounts.models import *`

`customers = Customer.objects.all()`

- returns a dictionary of objects

2. Now to show the first customer.

`print(customers.first())`

3. To get specifc customer you must use .get method

`customer2 = Customer.objects.get(name="Peter Piper")`
- `print(customer2)`
- `print(customer2.name)`
- `print(customer2.email)`
- `print(customer2.id)`

4. Now the issues comes if there are multiple peter pipers in the DB, this only returns one return at a time.

so you an use :

`customer2 = Customer.objects.get(id=2)`

5. Now query only peters orders, we can use filters, or query downards...using a "related query set".

```
Parent:
Customer(name, phone, email, date_created)

Child:
Order(customer(),product, date_created, status)
```
5.1 Top Down
RELATED SET EXAMPLE



```python
class ParentModel(models.Model):

        name = models.CharField(max_length=200, null=True)

class ChildModel(models.Model):

	parent = models.ForeignKey(ParentModel)

	name = models.CharField(max_length=200, null=True)

```

`parent = ParentModel.objects.first()`

#Returns all child models related to parent

# !!! note that with ChildModel we made all lower case and then _set afterwards to get them

`parent.childmodel_set.all()`

So the customer/person is the Parent, and the order is the child...

`customer2_orders = customer2.order_set.all()`

```
>>> customer2_orders = customer2.order_set.all()
>>> customer2_orders
<QuerySet [<Order: Order object (1)>, <Order: Order object (2)>]>
>>> customer2_orders.first()
<Order: Order object (1)>
>>> customer2_orders.first().product
<Product: Chicken>
>>>
```
Parent:
Customer(name, phone, email, date_created)

Child:
Order(customer(),product, date_created, status) 

5.2: Bottom Up (Child to Parent)

`order = Order.objects.first()`

`print(order.customer.name)`

Peter Piper

```
>>> orders = Order.objects.first()
>>> orders.product
<Product: Chicken>
>>> orders.name
Traceback (most recent call last):
  File "<console>", line 1, in <module>
AttributeError: 'Order' object has no attribute 'name'
>>> orders.customer.name
'Peter Piper'
>>>

```

6. Now lets do a filter:

#(8)***Returns products from products table with value of "Out Door" in category attribute

`products = Product.objects.filter(category="Outdoor")`

Try, just shows all products...like .all

`products = Product.objects.filter()`

`print(products)`

Can chain the filter like:

`products = Product.objects.filter(category="Outdoor", name="John Doe")`

??? not sure how you can use john doe ???

```
>>> products = Product.objects.filter(category="Indoor",name="Chicken")
>>> products
<QuerySet [<Product: Chicken>]>
>>>
```

7. Now sort data - products

`leastToGreatest = Product.objects.all().order_by('id') `

and reverse:

`greatestToLeast = Product.objects.all().order_by('-id') `

8. Now the many to many

`products = Product.objects.filter(tags__name="Sports")`

Note below, the unique tag that was created was only sport - see its case and letter sensitive
```
>>> products = Product.objects.filter(tags__name="Sports")
>>> products = Product.objects.filter(tags__name="sports")
>>> products
<QuerySet []>
>>> products = Product.objects.filter(tags__name="sport")
>>> products
<QuerySet [<Product: Ball>]>
>>>
```

References:

Get Last Login: https://stackoverflow.com/questions/11352495/get-last-login-time-for-a-certain-user-django

```
user = User.objects.get(username='user1')
last_login = user.last_login
```

https://tutorial.djangogirls.org/en/django_orm/

https://www.codementor.io/@overiq/basics-of-django-orm-cwamhcerp