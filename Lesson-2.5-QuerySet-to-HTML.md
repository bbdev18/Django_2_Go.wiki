# Lesson 2.5 QuerySet to HTML

Render data to templates and using template tags and do similar querysets in 
templates like we did in shell

First update the `navbar.hml` to:

```
      <li class="nav-item">
        <a class="nav-link" href="products">Products</a>
      </li>
```

1. Go to accounts/templates/products.html

We want to fill out the product page by querying from the DB and display in the HTMl, we do this in views.
So in accounts/views.py first add
```
    from .models import *
```
Then in the products funtion add, so we can now pass them into the template:
```
    products = Product.objects.all()
```
And then also add it to the render:
```
    return render(request, 'accounts/products.html', {'products':products})
```
Note we call {'name_of_key':key}
So now we can use products in the templates

Now you can go to the template for products.html and add the loop just under the table column names

So make a for loop:

```

						{% for i in products %}
						<tr>
							<td>{{i.name}}</td>
						</tr>
						{% endfor %}

```
Note:
```
The <table> tag defines an HTML table. Each table row is defined with a <tr> tag. Each table header is
 defined with a <th> tag. Each table data/cell is defined with a <td> tag. By default, the text in <th> elements are bold and centered.
```

```html
						{% for i in products %}

							{{i.name}}

						{% endfor %}
```
Would just print the names, one next to each other not in a row
```html
						{% for i in products %}
						<tr>
							{{i.name}}
						</tr>		
						{% endfor %}
```
Does the same as the previous step as you must assign the variable with the <td> tag to indicate
it needs to be assigned to a cell
```html

						{% for i in products %}
						
							<td>{{i.name}}</td>
							
						{% endfor %}
```
Now this one assigns it to a cell but in one row we we want for each new row assign a new variable.

Note difference between:
```html

						<tr> # Specifies only in one row assign these data values in the table
							<td>Product</td>
							<td>Category</td>
							<td>Price</td>
						</tr>
```
And: # only in one row assign these as headers
```html
						<tr>
							<th>Product</th>
							<th>Category</th>
							<th>Price</th>
						</tr>

```
2. Now to fill out the rest of the products info like category and price, just add it to the for loop:
```html
						{% for i in products %}
						<tr>
							<td>{{i.name}}</td>
							<td>{{i.category}}</td>
							<td>{{i.price}}</td>
						</tr>
						{% endfor %}

```
3. Now lets fill out the rest of the pages, start with the dashboard...
Go to views.py then the dashboard function "home" and query out all the variables we want to display in the template:

```python
orders = Order.objects.all()
customers = Customer.objects.all()

context = {'orders':orders, 'customers':customers}
```
and then add context to the return render:
```
    return render(request, 'accounts/dashboard.html',context)
```

4. Now go to dashboard template, and under the </tr> tag
for the "CUSTOMERS Card" add:
```python
	{% for customer in customers %}
	<tr>
		<td>{{customer.name}}</td>
		<td>{{customer.phone}}</td>

	</tr>

	{% endfor %}
```
Also changes
```python
				<tr>
					<th></th>
					<th>Customer</th>
					<th>Phone</th>
				</tr>

				from

				<tr>
					<th></th>
					<th>Customer</th>
					<th>Orders</th>
				</tr>
```

5. Now do the same a little below for the "last 5 orders"
```python
				{% for order in orders %}
				<tr>
					<td>{{order.product}}</td>
					<td>{{order.date_created}}</td>
					<td>{{order.status}}</td>
				</tr>

				{% endfor %}
```
Side: changed date_created from date_creatd

6. Now create some buttons for update and remove
```python
<td><a href="">Update</a></td>
<td><a href="">Delete</a></td>
```
7. Now add some stats with the dashboard, 

Note, don't try and query in tempalte html,
do the query in the view, then just pass that
variable to template. So in view.py in home function add:
```python
total_customers = customers.count()
# total_orders = Order.objects.all().count()
total_orders = orders.count()
delivered = orders.filter(status='Delivered').count()
pending = orders.filter(status='Pending').count()
```
Then add to context:
```python
context = {'orders':orders, 'customers':customers,
	'total_customers':total_customers,'total_orders':total_orders,
	'delivered':delivered,'pending':pending}
```
Note the reason why we can use theses in status
as it is inheriting or is a child of dashboard.

Sow add the variables in the card titles:
```
<h3 class="card-title"> HERE </h3>

<h3 class="card-title">{{total_orders}}</h3>
<h3 class="card-title">{{delivered}}</h3>
<h3 class="card-title">{{pending}}</h3>
```
