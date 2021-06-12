# Lesson 2.6 Dynamic URL Routing

Dynamic URL Routing & Templates

Go to customer page, so one template is used to to render different pages
So pass in customer id into template then render that
specific customers details on the template

in the urls.py

we want to pass it in data like this:
    path('customer/3/',views.customer)


So then we also have to make the view dynamic, as we will pass
in the primary key  

1. Now in views go to the customer function:
add the pk as primary key as input

and then also add: 
```python
def customer(request, pk_test)
customer = Customer.objects.get(id=pk_test)
```
2. Then we use the angle brackets in the urls.py like so:

    path('customer/<str:pk_test>/',views.customer)

instead of str you can also use int (int:year) or slug fields

So you can try http://127.0.0.1:8000/customer/3/ for EXAMPLE
...no data is shown as its not been sent to the template

Like in customer.html:
```html
			<p>Email: {{customer.email}} </p>
			<p>Phone: {{customer.phone}}</p>
```
Also get the orders to display:
```html
orders = customer.order_set.all()

				{% for order in orders %}
				<tr>
				<td>{{order.product}}</td>
				<td>{{order.product.category}}</td>
				<td>{{order.date_created}}</td>
				<td>{{order.status}}</td>
				<td><a href="">Update</a></td>
				<td><a href="">Remove</a></td>
				</tr>
				{% endfor %}
```
!!! see how you can reference product.category from order!!!

For order count:
```python
	order_count = orders.count() and then put it in the h3 tag
```
3. Styling, for the buttons update and remove add some BS:
```html
<a class = "btn btn-sm btn-info">
<a class = "btn btn-sm btn-danger">

<td><a class = "btn btn-sm btn-info" href="">Update</a></td>
<td><a class = "btn btn-sm btn-danger" href="">Remove</a></td>
```
Lesson 9.5:

https://www.youtube.com/watch?v=HsyPaQ_B8kY&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO&index=10
How we know build on the links:

in url patterns...give them names

```python
urlpatterns = [
    path('', views.home),
    path('products/', views.products),
    path('customer/<str:pk_test>/',views.customer),
]
```

to

```python
urlpatterns = [
    path('', views.home, name="home"),
    path('products/', views.products,name="products"),
    path('customer/<str:pk_test>/',views.customer,name="customer"),
]
```


1. Now finish up our dashboard and update buttons on the dashboard:
Go here:
```html
				{% for customer in customers %}
				<tr>
					<td>{{customer.name}}</td>
					<td>{{customer.phone}}</td>

				</tr>
```

    and add a button below <tr> first a link and then a dyamic url:

```html
<td><a href=" {% url 'customer' customer.id %}">View</td>
```

2. Similarly, Now finish up the links for the navbar:
```html
        <a class="nav-link" href="{% url 'home' %}">Dashbaord</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="{% url 'products' %}">Products</a>
```

Side add a blank heading to line up table in dashboard:
```html
<th></th>

<div class="row">
	<div class="col-md-5">
		<h5>CUSTOMERS:</h5>
		<hr>
		<div class="card card-body">
			<a class="btn btn-primary  btn-sm btn-block" href="">Create Customer</a>
			<table class="table table-sm">
				<tr>
					<th></th>
					<th>Customer</th>
					<th>Phone</th>
				</tr>
```
3. Add some BS to the dashboard buttons for view, update, and delete

```
class = "btn btn-sm btn-info"
class = "btn btn-sm btn-danger"
```
