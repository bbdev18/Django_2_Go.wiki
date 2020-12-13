# CRM Project

Link for Dennis Ivy Youtube Crashcourse: 

[Link](https://www.youtube.com/watch?v=xv_bwpA_aEA&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO)


***
## Lesson 2: Setting up urls and creating views

1. Hack way of using `urls.py`, create two views:
- add: 

`from django.http import HttpResponse`

Then below that:

This function needs to take in a request, and returns a http response, and lets just a string to return

```
def home(request):
	return HttpResponse('bismillah')

def contact(request):
	return HttpResponse('Sabuhul Khayr')
```

2. Now back in `urls.py` we are going to add a new path to the list,
and in the path we need to connect that path to a view (function)

`urlpatterns = [...,path('',home),path('about/',contact),]`

3. Now run the server and check you understand how those urls are displayed

4. Delete those now in the urlpatterns and the functions(views) from `urls.py` file and copy HttpResponse lib

5. Now go to you your, accounts folder, and we want to put in the `accounts/views.py` file those two functions home and contact, 
we also need to create a `urls.py` file in accounts app folder

6. Now we want to use this unique `/accounts/urls.py` file to not the main one

7. Copy everything from `project/urls.py` except the imports, and past to `accounts/urls.py`

8. Copy `django.http import HttpResponse` to `accounts/views.py`

9. Build , in `accounts/views.py`, out three simple functions
* home, 
* products
* contacts 


10. Next we need to import the accounts/views.py into the accounts/urls.py file using the base import command:
from . import views

11. Now updated our `urlpatterns`, we need our pattern and associated views_functions:
```
urlpatterns = [ 
path('', views.home),
path('products/', views.products), 
path('customer/', views.customer),  

]
```

12. Now got back to base `project/url.py`, and after ...`import path` add `include`

13. And then under `urlpatterns` add:

`path('', include('accounts.urls'))`

14. Next lesson we are not going to return static `HttpResponse` but a dynamic template. So this, when you go to base url pattern, go to `accounts.urls` and then handle check for those patterns and their corresponding views.


***
