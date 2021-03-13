# CRM Project

Link for Dennis Ivy Youtube Crashcourse: 

[Link](https://www.youtube.com/watch?v=xv_bwpA_aEA&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO)


***
## Lesson 2: Setting up urls and creating views

### Using the `urls.py` To Run HTML
This is a hack way of using `urls.py` with the following code:
```python
from django.contrib import admin
from django.urls import path
#1 added HttpResponse below
from django.http import HttpResponse

#1 added two functions below
def homePage(request):
	return HttpResponse('homePage')

def Page1(request):
	return HttpResponse('Page1')

#1 added two paths home and contact
urlpatterns = [
    path('admin/', admin.site.urls),
    path('',homePage),
    path('Page1/',Page1),
]
```
So what we did was create two views in `project/urls.py` and added: 

`from django.http import HttpResponse`

Then below that the functions need to take in a request, and returns a http response, and returns a string

```python
def homePage(request):
	return HttpResponse('homePage')

def Page1(request):
	return HttpResponse('Page1')
```

Then we added a new path to the list, and in the path we needed to connect that path to a view (function)

`urlpatterns = [...,path('',homePage),path('Page1/',Page1),]`

Now run the server and check you understand how those urls are displayed

## Using the App To Run HTML

The following code must be updated:

`proj\urls.py`:
```python
from django.contrib import admin
#2 added include after path
from django.urls import path, include
#1 added HttpResponse below
from django.http import HttpResponse

#1 added two functions below
def homePage(request):
	return HttpResponse('homePage')

def Page1(request):
	return HttpResponse('Page1')

#1 added two paths home and contact
#2 added include(accounts.urls)
urlpatterns = [
    path('admin/', admin.site.urls),
    path('',homePage),
    path('Page1/',Page1),
    path('', include('account.urls')),
]
```

`account\urls.py`:
```python
#2 Created this urls.py file
#2 Added these two imports below
from django.urls import path
from . import views


#2 Added these urlpatterns below
urlpatterns = [ 
path('appView1/', views.appView1),
path('appView2/', views.appView2),  

]
```

`account\views.py`
```python
from django.shortcuts import render
#2 added HttpResponse
from django.http import HttpResponse

# Create your views here.
#2 added two views home2 and contact2
def appView1(request):
	return HttpResponse('appView1')

def appView2(request):
	return HttpResponse('appView2')
```

Instructions:
1. Delete those now in the urlpatterns and the functions(views) from `urls.py` file and copy HttpResponse lib

2. Now go to you your, accounts folder, and we want to put in the `accounts/views.py` file those two functions home and contact, 
we also need to create a `urls.py` file in accounts app folder

3. Now we want to use this unique `/accounts/urls.py` file, not the main one

4. Copy everything from `proj/urls.py` except the imports, and past to `account/urls.py`

5. Copy `django.http import HttpResponse` to `accounts/views.py`

6. Build , in `account/views.py`, out three simple functions
* appView1
* appView2

7. Next we need to import the accounts/views.py into the accounts/urls.py file using the base import command:
`from . import views`

8. Now updated our `urlpatterns`, we need our pattern and associated views_functions:
```python
urlpatterns = [ 
path('appView1/', views.appView1),
path('appView2/', views.appView2),  
```

9. Now got back to base `proj/url.py`, and after ...`import path` add `include`

10. And then under `urlpatterns` add:

`path('', include('account.urls'))`

11. Next lesson we are not going to return static `HttpResponse` but a dynamic template. So this, when you go to base url pattern, go to `account.urls` and then handle check for those patterns and their corresponding views.


***
