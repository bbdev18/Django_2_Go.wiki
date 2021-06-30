Now we come to the frontend section of creating our first website.

There are many ways to do this, but again following this tutorial is the quickest way to get up and running. 

Firstly, we have to create an html file, let us call it `main.html` and place it in your `projname` folder so your folder/file structure should look like this:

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

This is a standard template that you can use for any frontend html page. Now run your server again in your PS and go to `localhost:8000/main` in your browser and you should see:

![image](https://user-images.githubusercontent.com/63326895/111277582-4b583400-8641-11eb-8144-0d6ef7947407.png)

So this quite a boring page and it does not have many features of modern websites. That is why we are going to use something called Bootstrap that allows us to create HTML pages with modern features. Go to the following link below:

[Bootstrap Layout Builder](https://www.layoutit.com/build)

You should see the following:

![image](https://user-images.githubusercontent.com/63326895/111281913-1c908c80-8646-11eb-8307-9c7570c079ff.png)

This is a Bootstrap builder which allows you to add all kinds of features to your website. We won't go into much detail here as we will just use their default code for now. On that Bootstrap page click on the `Download` button and copy and paste the HTML code that pops up in the screen which should be:

```html
<div class="container-fluid">
	<div class="row">
		<div class="col-md-12">
			<nav class="navbar navbar-expand-lg navbar-light bg-light">
				 
				<button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#bs-example-navbar-collapse-1">
					<span class="navbar-toggler-icon"></span>
				</button> <a class="navbar-brand" href="#">Brand</a>
				<div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
					<ul class="navbar-nav">
						<li class="nav-item active">
							 <a class="nav-link" href="#">Link <span class="sr-only">(current)</span></a>
						</li>
						<li class="nav-item">
							 <a class="nav-link" href="#">Link</a>
						</li>
						<li class="nav-item dropdown">
							 <a class="nav-link dropdown-toggle" href="http://example.com" id="navbarDropdownMenuLink" data-toggle="dropdown">Dropdown link</a>
							<div class="dropdown-menu" aria-labelledby="navbarDropdownMenuLink">
								 <a class="dropdown-item" href="#">Action</a> <a class="dropdown-item" href="#">Another action</a> <a class="dropdown-item" href="#">Something else here</a>
								<div class="dropdown-divider">
								</div> <a class="dropdown-item" href="#">Separated link</a>
							</div>
						</li>
					</ul>
					<form class="form-inline">
						<input class="form-control mr-sm-2" type="text" /> 
						<button class="btn btn-primary my-2 my-sm-0" type="submit">
							Search
						</button>
					</form>
					<ul class="navbar-nav ml-md-auto">
						<li class="nav-item active">
							 <a class="nav-link" href="#">Link <span class="sr-only">(current)</span></a>
						</li>
						<li class="nav-item dropdown">
							 <a class="nav-link dropdown-toggle" href="http://example.com" id="navbarDropdownMenuLink" data-toggle="dropdown">Dropdown link</a>
							<div class="dropdown-menu dropdown-menu-right" aria-labelledby="navbarDropdownMenuLink">
								 <a class="dropdown-item" href="#">Action</a> <a class="dropdown-item" href="#">Another action</a> <a class="dropdown-item" href="#">Something else here</a>
								<div class="dropdown-divider">
								</div> <a class="dropdown-item" href="#">Separated link</a>
							</div>
						</li>
					</ul>
				</div>
			</nav>
			<div class="jumbotron">
				<h2>
					Hello, world!
				</h2>
				<p>
					This is a template for a simple marketing or informational website. It includes a large callout called the hero unit and three supporting pieces of content. Use it as a starting point to create something more unique.
				</p>
				<p>
					<a class="btn btn-primary btn-large" href="#">Learn more</a>
				</p>
			</div>
		</div>
	</div>
	<div class="row">
		<div class="col-md-4">
			<h2>
				Heading
			</h2>
			<p>
				Donec id elit non mi porta gravida at eget metus. Fusce dapibus, tellus ac cursus commodo, tortor mauris condimentum nibh, ut fermentum massa justo sit amet risus. Etiam porta sem malesuada magna mollis euismod. Donec sed odio dui.
			</p>
			<p>
				<a class="btn" href="#">View details »</a>
			</p>
		</div>
		<div class="col-md-4">
			<h2>
				Heading
			</h2>
			<p>
				Donec id elit non mi porta gravida at eget metus. Fusce dapibus, tellus ac cursus commodo, tortor mauris condimentum nibh, ut fermentum massa justo sit amet risus. Etiam porta sem malesuada magna mollis euismod. Donec sed odio dui.
			</p>
			<p>
				<a class="btn" href="#">View details »</a>
			</p>
		</div>
		<div class="col-md-4">
			<h2>
				Heading
			</h2>
			<p>
				Donec id elit non mi porta gravida at eget metus. Fusce dapibus, tellus ac cursus commodo, tortor mauris condimentum nibh, ut fermentum massa justo sit amet risus. Etiam porta sem malesuada magna mollis euismod. Donec sed odio dui.
			</p>
			<p>
				<a class="btn" href="#">View details »</a>
			</p>
		</div>
	</div>
</div>
```

Take this code and paste it just below the `<p> Django 2 Go - Paragraph Text </p>` line. Then refresh your `localhost:8000/main` page again and you should see the following:

![image](https://user-images.githubusercontent.com/63326895/111282330-8d37a900-8646-11eb-901a-f72596132eb2.png)

Ok, so it seems more text was added but it does not look very nice! Yes, that is because we need to tell the HTML page to use the Bootstrap libraries.

To do that go to the following link:

https://www.bootstrapcdn.com/

and then copy the CSS link (we won't need the JavaScript one for now):

![image](https://user-images.githubusercontent.com/63326895/111283674-0be11600-8648-11eb-993a-1ab2ce8bdcdb.png)

Here is the link you need to use:

```
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" integrity="sha384-JcKb8q3iqJ61gNV9KGb8thSsNjpSL0n8PARn9HuZOnIxN0hoP+VmmDGMN5t9UJ0Z" crossorigin="anonymous">
```

Now take this link and paste it right under: `<title>Django 2 Go - Title</title>`:

```html
<!DOCTYPE html>
<html>
<head>
	<title>Django 2 Go - Title</title>

  <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" integrity="sha384-JcKb8q3iqJ61gNV9KGb8thSsNjpSL0n8PARn9HuZOnIxN0hoP+VmmDGMN5t9UJ0Z" crossorigin="anonymous">

</head>
<body>
...
```

You can also delete these lines as we won't be needing them anymore:

```html
 <h1> Django 2 Go - Header </h1>
 <p> Django 2 Go - Paragraph Text </p>
```

Now refresh your `localhost:8000/main` page and you should see:

![image](https://user-images.githubusercontent.com/63326895/111284568-e56faa80-8648-11eb-9254-0fa077c598a4.png)

Looks a lot better!


***


In the next lesson we are going to personalize the page and some features!
[Lesson 1.4: Personalize Your Website](https://github.com/bbdev18/Django_2_Go/wiki/Lesson-1.4:-Personalize-Your-Website)


