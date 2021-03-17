So this lesson will show you the simplest way of creating a very simple Django website. There are better ways by creating 'Apps' but that is only for more involved sites.

Now, in the file `urls.py` add the following code under the `#1...` comments are as shown:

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

Now in the PS run the server and go to `localhost:8000` and you should see:

![image](https://user-images.githubusercontent.com/63326895/111277942-ac800780-8641-11eb-8abe-ee6716c982c8.png)

And `localhost:8000/page1` and you should see:

![image](https://user-images.githubusercontent.com/63326895/111277993-bace2380-8641-11eb-9935-12916419d582.png)

Now we are going to setup a frontend html. To do this we need to use the render return function. 

So now add the following code under `#2...` comments so your code should now look this in `urls.py`:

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

We also need to add two more lines of code to the `settings.py`. First at the top of the file under the `#3...` comment:

```python
from pathlib import Path
#3 added below: import os 
import os

# Build paths inside the project like this: BASE_DIR / 'subdir'.
BASE_DIR = Path(__file__).resolve().parent.parent
```

Then in the middle of the file by the `TEMPLATES` settings section:

```python
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
#3 added below: os.path.join(BASE_DIR, '')
        'DIRS': [os.path.join(BASE_DIR, '')],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```


***


If you now run the `http://127.0.0.1:8000/main/` page it will not work as we have not developed the `main.html` file yet. That we will do in the next lesson. [Lesson 1.3: HTML Setup](https://github.com/bbdev18/Django_2_Go/wiki/Lesson-1.3:-HTML-Setup)








