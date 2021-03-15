# Djang2Go

***
## Lesson 2: Setting up urls and creating views

### Using the `urls.py` To Run HTML
This is the simplest way of creating a very simple Django website. More involved sites require you create 'Apps'.

In the file `urls.py` add the following code:

```python
from django.contrib import admin
from django.urls import path
#1 added HttpResponse below
from django.http import HttpResponse

#1 added two functions below
def homePage(request):
	return HttpResponse('homePage')

def page1(request):
	return HttpResponse('page1')

#1 added two paths home and contact
urlpatterns = [
    path('admin/', admin.site.urls),
    path('',homePage),
    path('page1/',page1),
]
```
We created two views (or functions) in `projname/urls.py` and added: 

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

## Creating an App To Run HTML

In your Django terminal type the followin:

`python manage.py startapp appname`

Then the following code must be updated:

`projname\urls.py`:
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
#2 added include(appname.urls)
urlpatterns = [
    path('admin/', admin.site.urls),
    path('',homePage),
    path('Page1/',Page1),
    path('', include('appname.urls')),
]
```
Then create this file in the folder `appname\urls.py` and add the code:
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

Now in `account\views.py` add the following code:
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

***
