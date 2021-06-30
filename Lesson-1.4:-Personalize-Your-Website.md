Here we will just be editing/updating the HTML page and changing some of the CSS. If you have no experience with CSS that is fine, this tutorial assumes that.

First let us change the color scheme and some text. 

Go to the `<div class="jumbotron` and update with the following:

```html
<div class="jumbotron text-center" style="background-color: #f4511e; color: white;">
	<h2>
		Welcome to Dango 2 Go!
	</h2>
	<p>
		This is a blog for simple Django tutorials.
	</p>
	<p>
		<a class="btn btn-primary btn-large btn-info" href="#">Learn more</a>
	</p>
</div>
```

This gives us:

![image](https://user-images.githubusercontent.com/63326895/111406608-45af2c80-86db-11eb-9b00-fb6dde7ae5e0.png)


Let us update the navbar and remove a lot of links so you are only left with. 

Go to `<nav class="navbar` and update the following :

```html
<nav class="navbar navbar-expand-lg navbar-light bg-light">				 
    <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#bs-example-navbar-collapse-1">
        <span class="navbar-toggler-icon"></span>
    </button> <a class="navbar-brand" href="#">Django 2 Go!</a>
    <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
        <ul class="navbar-nav">
            <li class="nav-item active">
                 <a class="nav-link" href="#">Home <span class="sr-only">(current)</span></a>
            </li>
            <li class="nav-item">
                 <a class="nav-link" href="#">About</a>
            </li>
    </div>
</nav>

```

This gives us:

![image](https://user-images.githubusercontent.com/63326895/111406662-5c558380-86db-11eb-879d-339c250cb269.png)


We can update the paragraph info. 

Go to <div class="row"> and update the following:

```html
<div class="row">
		<div class="col-md-4">
			<h2>
				Learn!
			</h2>
			<p>
				Learn the exciting world of Django!
			</p>
		</div>
		<div class="col-md-4">
			<h2>
				Enjoy!
			</h2>
			<p>
				Enjoy and have fun with Django!
			</p>
		</div>
		<div class="col-md-4">
			<h2>
				Discover!
			</h2>
			<p>
				Discover the endless possibilities!
			</p>
		</div>
	</div>
```

This gives us:

![image](https://user-images.githubusercontent.com/63326895/111406708-7000ea00-86db-11eb-9db9-37fd0ddb3aaf.png)


Now the last thing we are going to add is an image called `map.jpg`. To do this there a few steps. The first step is just to add the following line of code ```<img src="/static/images/map.jpg" style="width:100%"> ``` under the second last `</div>`:

```html
		<div class="col-md-4">
			<h2>
				Discover!
			</h2>
			<p>
				Discover the endless possibilities!
			</p>
		</div>
	</div>

	<img src="/static/images/map.jpg" style="width:100%"> 

</div>

</body>
</html>

```

The second step is to add this line of code `STATICFILES_DIRS = [os.path.join(BASE_DIR, 'static')]` at the very end of the `settings.py` file:

```python

# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/3.1/howto/static-files/

STATIC_URL = '/static/'

STATICFILES_DIRS = [
    os.path.join(BASE_DIR, 'static')
]

```

Lastly, create the folder called `static/images/`:

```python
.../projname/
- manage.py

- db.sqlite3

- main.html

- static/images/

- projname/

  - wsgi.py

  - urls.py

  - settings.py

  - asgi.py
```
Might need to restart the server and then if you refresh your page you should get:

![image](https://user-images.githubusercontent.com/63326895/111407330-557b4080-86dc-11eb-8292-e92605d400a9.png)


***

This is it! I hope you were able to get everything working. If you want a copy of project code you can get it at the code repo:
https://github.com/bbdev18/Django_2_Go

All the best!




