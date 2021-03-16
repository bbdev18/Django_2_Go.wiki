## Lesson 2: Setting up urls and creating views

### Using the `urls.py` To Run HTML
This is the simplest way of creating a very simple Django website. More involved sites require you create 'Apps'.

In the file `urls.py` add the following code under the `#1...` comments are as shown:

```python
from django.contrib import admin
from django.urls import path
#1 added HttpResponse below
from django.http import HttpResponse

#1 added homePage function/view below
def homePage(request):
	return HttpResponse('homePage')

#1 added page1 function/view below
def page1(request):
	return HttpResponse('page1')


urlpatterns = [
    path('admin/', admin.site.urls),
#1 added two paths home and contact
    path('',homePage),
    path('page1/',page1),
]
```

Now run the server and go to `localhost:8000` and you should see:

![image](https://user-images.githubusercontent.com/63326895/111277942-ac800780-8641-11eb-8abe-ee6716c982c8.png)

And `localhost:8000/page1` and you should see:

![image](https://user-images.githubusercontent.com/63326895/111277993-bace2380-8641-11eb-9935-12916419d582.png)

Now we are going to setup a proper frontend html. Do this we need to use the render return function. Add the following code under `#2...` comments so your code should now look this in `urls.py`:

```python
from django.contrib import admin
from django.urls import path
#1 added HttpResponse below
from django.http import HttpResponse
#2 added render below
from django.shortcuts import render

#1 added homePage function/view below
def homePage(request):
	return HttpResponse('homePage')

#1 added page1 function/view below
def page1(request):
	return HttpResponse('page1')

#2 added mainView function/view
def mainView(request):
    return render(request, 'main.html')


urlpatterns = [
    path('admin/', admin.site.urls),
#1 added two paths home and contact
    path('',homePage),
    path('page1/',page1),
#2 added main page 
    path('main/',mainView),
    
]
```






