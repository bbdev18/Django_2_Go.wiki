# CRM Project

Link for Dennis Ivy Youtube Crashcourse: 

[Link](https://www.youtube.com/watch?v=xv_bwpA_aEA&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO)


***
## Lesson 2: Setting up urls and creating views

### Using the `urls.py` To Run HTML
This is a hack way of using `urls.py` with the following code:
```python
from django.contrib import admin
from django.urls import path, include
from django.http import HttpResponse

def home(request):
	return HttpResponse('bismillah')

def contact(request):
	return HttpResponse('Sabuhul Khayr')


urlpatterns = [
    path('admin/', admin.site.urls),
    path('',home),
    path('about/',contact),
]

```
So what we did was create two views in `project/urls.py` and added: 

`from django.http import HttpResponse`

Then below that the functions need to take in a request, and returns a http response, and returns a string

```
def home(request):
	return HttpResponse('bismillah')

def contact(request):
	return HttpResponse('Sabuhul Khayr')
```

Then we added a new path to the list, and in the path we needed to connect that path to a view (function)

`urlpatterns = [...,path('',home),path('about/',contact),]`

Now run the server and check you understand how those urls are displayed

## Using the App To Run HTML

4. Delete those now in the urlpatterns and the functions(views) from `urls.py` file and copy HttpResponse lib

5. Now go to you your, accounts folder, and we want to put in the `accounts/views.py` file those two functions home and contact, 
we also need to create a `urls.py` file in accounts app folder

6. Now we want to use this unique `/accounts/urls.py` file, not the main one

7. Copy everything from `project/urls.py` except the imports, and past to `accounts/urls.py`

8. Copy `django.http import HttpResponse` to `accounts/views.py`

9. Build , in `accounts/views.py`, out three simple functions
* home, 
* products
* contacts 


10. Next we need to import the accounts/views.py into the accounts/urls.py file using the base import command:
`from . import views`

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
