# Setup html and views

Now we come to the frontend section of the creating our first website.

There are many ways to do this, but again following this tutorial is the quickest way to get up and running. Note, for more involved sites there a slightly different way which we will cover in other lessons.

First thing we have to is create an html file, let us call it `main.html` and place it in your `projname` folder so your folder/file structure should look like this:

```python
.../projname/
- manage.py

- db.sqlite3

- main.html

- projname/

  - wsgi.py

  - urls.py

  - settings.py

  - asgi.py
```

Now in the `main.html` file add the following code:

```html
<!DOCTYPE html>
<html>
<head>
	<title>Django 2 Go - Title</title>
</head>
<body>
 <h1> Django 2 Go - Header </h1>
 <p> Django 2 Go - Paragraph Text </p>

</body>
</html>
```



This is a standard template that you can use for any frontend html page. Now run your server again and go to `localhost:8000/main` and you should see:
![image](https://user-images.githubusercontent.com/63326895/111277582-4b583400-8641-11eb-8144-0d6ef7947407.png)



[Bootstrap Layout Builder](https://www.layoutit.com/build)

We are going to add some html to our project and render them out to our views
We are also going to look at template inheritence, reuse sections of code like a navbar so we dont have to rebuild in each template...just input into our main template and reuse it
We will use bootstrap in my code

1. Create a folder called `accounts/templates` and then a folder inside `templates/accounts`

2. In `templates/accounts` create a file called `dashboard.html`

3. Add some standard html, use auto populate: Type `<ht` and then `tab` it will auto fill:
```html
<!DOCTYPE html>
<html>
<head>
	<title></title>
</head>
<body>

</body>
</html>
```
4. Give it a tile and add h1 tag so its obvious we are rendering a template not a simple string:
```html
	<title>CRM</title>
</head>
<body>

	<h1>Dashboard</h1>

</body>
</html>
```

5. Django accounts app structure should look like:
- accounts
  - templates
     - accounts
       - dashboard.html
       - profile.html
       - customer.html


6. In `accounts/views.py` replace the functions return `HttpResponse('bismillah')` with:

`return render(request, 'accounts/dashboard.html')`

7. Now create two new htmls in `template/accounts` called `products.html` and `customer.html` and
repeat the steps in 4 and 6 to now display `h1 tags` text `<h1>Products Page</h1>` `<h1>Customer Page</h1>`
instead of the string

8. Template inheritence:
Its quite redundant what we did with products and customer. So we create a customer html. Lets start with a navbar.
Now for a navbar we would have to recreate our header, body tag and everything else. So we will create
a base template called `main.html` in `templates/accounts` . Then everything unique to each page is only in that html

9. In `main.html` put:

```html
<!DOCTYPE html>
<html>
<head>
	<title>CRM</title>
</head>
<body>

<h1> Navbar </h1>
<hr>

{% block content %}
 # The child template will sit in here, be it products, customer...

{% endblock %}

<hr>
<h5>Our Footer</h5>

</body>
</html>
```

10. Now the child template being `dashboard.html`, we must inherit from `main.html` template with extend and create block tag:

```html
{% extends 'accounts/main.html' %}

{% block content %}
	
<p>Dashboard</p>

{% endblock %}
```

11. Now do the same as in 10 for products and customer page.

12.
```html
{% extends 'accounts/main.html' %}

{% block content %}
	
<p>Products</p>

{% endblock %}

```

13.
```html
{% extends 'accounts/main.html' %}

{% block content %}
	
<p>Customer</p>

{% endblock %}
```

14. We now need a parent template for products and customer template. Copy what was done dashboard to products and customer.
We end with `{% endblock content %}` not `{% endblock %}` as its not specific to the block its ending 

15. Might not want all code in one page in main - like the navbar code - so create another html `accounts/navbar.html` which 
sits in `main.html` its gonna get bigger so we want to separate it out

16. Now copy the navbar code - two lines, so `navbar.html` is:
```html
	<h1>Navbar</h1>
	<hr>

```
And cut and paste in `navbar.html`

17. Just like extends we are now just going to include within `main.html` just below the first `<body>` tag:
```html
<!DOCTYPE html>
<html>
<head>
	<title>CRM</title>
</head>
<body>
	{% include 'accounts/navbar.html' %}

	{% block content %}
	# This is will store our dashboard info, products, and customer depending on what url is sent

	{% endblock %}

<hr>
<h5>Our Footer</h5>

</body>
</html>
```

This is really cool and was we can put this any where multiple times and there it will be, for example you can put in the
products.html in its block. So we put it in main and it will be included in all pages.

18. Now we will do some styling with bootstrap - libraries that includes a lot of css and html for us.
Lets start with the `nabar.html`, go to: `https://getbootstrap.com/docs/4.0/components/navbar/` choose the `Nav` html code and copy it,
and paste it into our `navbar.html`, that replaces everything that was there.

Note, this just gives us the html no BootStrap.

19. To Style it we need the `bootstrap cdn link` - `https://getbootstrap.com/docs/4.3/getting-started/introduction/` then grab
the link for the css.
`<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">`

This you actually paste in your `main.html` page not the `navbar.html` page, very useful. Put this under the title tag. So the entire website will inherit it.

20. To change colour scheme from light to dark:
```html
<nav class="navbar navbar-expand-lg navbar-light bg-light">
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
```
21. Now we need to add in some JS for the hamburger bar to work. Go back to the same link in 19, and copy the JS part:
```html
<script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.7/umd/popper.min.js" integrity="sha384-UO2eT0CpHqdSJQ6hJty5KVphtPhzWj9WO1clHTMGa3JDZwrnQq4sF86dIHNDz0W1" crossorigin="anonymous"></script>
<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js" integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous"></script>
```
and put it in the `main.html` page under the /body tag.

22. Clean up code of navbar, remove:
- disabled
-  `<span class="sr-only">(current)</span>`
- and change text to match our pages:

```html
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <a class="navbar-brand" href="#">Navbar</a>
  <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
    <span class="navbar-toggler-icon"></span>
  </button>
  <div class="collapse navbar-collapse" id="navbarNav">
    <ul class="navbar-nav">
      <li class="nav-item active">
        <a class="nav-link" href="#">Dashboard</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="#">Products</a>
      </li>
    </ul>
  </div>
</nav>
```

23. Now we are going to build the dashboard layout, get the the html code, and for copy everything except the include of `status.html`
`https://github.com/divanov11/crash-course-CRM/blob/Part-3-Templates-and-Inheritance/crm1_v3_templates/accounts/templates/accounts/dashboard.html`

Copy the code in the block content

24. Bootstrap has something called layout builders, and also something we use cards. We first able to build a row:
```html
<div class="row">
<!-- Comment: then we setup columns and its size, in total 12 here its 5/12 -->

	<div class="col-md-5">
		<h5>CUSTOMERS:</h5>
		<hr>
<!-- Comment: here is the bootstrap card -->
		
		<div class="card card-body">
			<a class="btn btn-primary  btn-sm btn-block" href="">Create Customer</a>
			<table class="table table-sm">
				<tr>
					<th></th>
					<th>Customer</th>
					<th>Orders</th>
				</tr>

			</table>
		</div>
	</div>
<!-- Comment: then we have another column setup, here its 7/12 -->

	<div class="col-md-7">
		<h5>LAST 5 ORDERS</h5>
		<hr>
		--> here is the bootstrap card <--
		<div class="card card-body">
			<a class="btn btn-primary  btn-sm btn-block" href="">Create Order</a>
			<table class="table table-sm">
				<tr>
					<th>Product</th>
					<th>Date Orderd</th>
					<th>Status</th>
					<th>Update</th>
					<th>Remove</th>
				</tr>
		
			</table>
		</div>
	</div>

</div>
```

25. Now add a `status.html` to show customer stats. Get html code from:
`https://github.com/divanov11/crash-course-CRM/blob/Part-3-Templates-and-Inheritance/crm1_v3_templates/accounts/templates/accounts/status.html
`
Made up from 1 row and 4 columns:

```html
<br>

<div class="row">
	<div class="col">
		<div class="col-md">
			<div class="card text-center text-white  mb-3" id="total-orders">
			  	<div class="card-header">
			  		<h5 class="card-title">Total Orders</h5>
			  	</div>
			  	<div class="card-body">
			    	<h3 class="card-title"></h3>
			  	</div>
			</div>
		</div>
	</div>

	<div class="col">
		<div class="col-md">
			<div class="card text-center text-white  mb-3" id="orders-delivered">
			  	<div class="card-header">
			  		<h5 class="card-title">Orders Delivered</h5>
			  	</div>
			  	<div class="card-body">
			    	<h3 class="card-title"></h3>
			  	</div>
			</div>
		</div>
	</div>

	<div class="col">
		<div class="col-md">
			<div class="card text-center text-white  mb-3" id="orders-pending">
			  	<div class="card-header">
			  		<h5 class="card-title">Orders Pending</h5>
			  	</div>
			  	<div class="card-body">
			    	<h3 class="card-title"></h3>
			  	</div>
			</div>
		</div>
	</div>
</div>
```

Also add `{%  include 'accounts/status.html' %}` to the `dashboard.html` file just under `{% block content %}`

26. Now add some css to the status columns, get the css from 
`https://github.com/divanov11/crash-course-CRM/blob/Part-3-Templates-and-Inheritance/crm1_v3_templates/accounts/templates/accounts/main.html`

Then go to `main.html`:
under the last `<link rel...>`
```html
<style>		
		#logo{
		}

		body{
			background-color: #ebeff5;
		}
		# See in status.html - see the id = total-orders
		#total-orders{
			background-color: #4cb4c7;
		}
		# See in status.html - see the id = orders-delivered
		#orders-delivered{
			background-color: #7abecc;
		}
		# See in status.html - see the id = orders-pending
		#orders-pending{
			background-color: #7CD1C0;
		}

	</style>
```

Note that 
`status.html` - see the id = total-orders is linked to:
		`total-orders{...`

27. For the products page, we just adding a table:
From the link:
`https://github.com/divanov11/crash-course-CRM/blob/Part-3-Templates-and-Inheritance/crm1_v3_templates/accounts/templates/accounts/products.html`
```html
		<br>

		<div class="row">
			<div class="col-md">
				<div class="card card-body">
					<h5>Products</h5>
				</div>
				<div class="card card-body">
					<table class="table">
						<tr>
							<th>Product</th>
							<th>Category</th>
							<th>Price</th>
						</tr>
						
					</table>
				</div>
			</div>
			
		</div>
```
28. Now for the customers page, from the link:
`https://github.com/divanov11/crash-course-CRM/blob/Part-3-Templates-and-Inheritance/crm1_v3_templates/accounts/templates/accounts/customer.html`

We have 3 rows, tables, search bar, and another table
```html
<br>

<div class="row">
	<div class="col-md">
		<div class="card card-body">
			<h5>Customer:</h5>
			<hr>
			<a class="btn btn-outline-info  btn-sm btn-block" href="">Update Customer</a>
			<a class="btn btn-outline-danger  btn-sm btn-block" href="">Delete Customer</a>

		</div>
	</div>

	<div class="col-md">
		<div class="card card-body">
			<h5>Contact Information</h5>
			<hr>
			<p>Email: </p>
			<p>Phone: </p>
		</div>
	</div>

	<div class="col-md">
		<div class="card card-body">
			<h5>Total Orders</h5>
			<hr>
			<h1 style="text-align: center;padding: 10px"></h1>
		</div>
	</div>
</div>


<br>
<div class="row">
	<div class="col">
		<div class="card card-body">
			<form method="get">

		    <button class="btn btn-primary" type="submit">Search</button>
		  </form>
		</div>
	</div>
	
</div>
<br>

<div class="row">
	<div class="col-md">
		<div class="card card-body">
			<table class="table table-sm">
				<tr>
					<th>Product</th>
					<th>Category</th>
					<th>Date Orderd</th>
					<th>Status</th>
					<th>Update</th>
					<th>Remove</th>
				</tr>

			</table>
		</div>
	</div>
</div>
```