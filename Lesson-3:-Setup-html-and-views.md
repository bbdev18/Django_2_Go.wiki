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

