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



