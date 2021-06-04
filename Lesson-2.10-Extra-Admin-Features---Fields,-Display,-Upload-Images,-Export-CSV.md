# Lesson 2.10 Extra Admin Features - Fields, Display, Upload Images

Useful features for fields in "models.py" for classes. So we have two classes below. The first is the main UILog class. 

```python

class UILog(models.Model):
	STATUS_ONE = (
		('Issue','Issue'),
		('Feature','Feature'),
	)

	STATUS_TWO = (
		('Urgent','Urgent'),
		('Mid term','Mid term'),
		('Long term','Long term'),
	)

	name = models.CharField(('User Name'), max_length=200, null=True)
	related_log = models.CharField(('Related Log ID (if required)'), max_length=200, null=True)
	title = models.CharField(max_length=200, null=True)
	description = models.TextField()
	category = models.CharField(max_length=200, null=True,choices=STATUS_ONE)
	status = models.CharField(max_length=200, null=True,choices=STATUS_TWO)
	log_image = models.ImageField(('Screenshot'),null=True, blank=True) 
	date_created = models.DateTimeField(auto_now_add=True, null=True)

	def __str__(self):
		return self.name


class UILogAdmin(admin.ModelAdmin):
	list_display = ('id','name', 'title', 'category','status','log_image','date_created')
        list_filter = ('name','category','status','date_created')
        search_fields = ['name', 'title']

```

1. You will see `name = models.CharField(('User Name'), max_length=200, null=True)` has `('User Name')` which is the displayed string name you 
will see in the admin page.

2. You will also see `description = models.TextField()` is a larger text area greater than 255 compared to `CharField`.

3. The other `class UILogAdmin` is used to display and filter the field names. Note the following also needs to be added in the `accounts/admin.py` file:

```python
admin.site.register(UILog, UILogAdmin)
```

4. For uploading images `log_image = models.ImageField(('Screenshot'),null=True, blank=True)`. This creates a few setup features:

4.1 In `settings.py` if this code has not been added this should be. Note that a `static/images` folder needs to also be created:

```python
MEDIA_URL = '/images/'

STATICFILES_DIRS = [
    os.path.join(BASE_DIR, 'static')
]

MEDIA_ROOT = os.path.join(BASE_DIR, 'static/images')
```
4.2 In `urls.py` the following should be added:

```python

from django.contrib import admin
from django.urls import include, path

# added:
from django.conf.urls.static import static
from django.conf import settings

urlpatterns = [
    path('accounts/', include('accounts.urls')),
    path('admin/', admin.site.urls),
]

#added:
urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)


```

References: 
1. https://learndjango.com/tutorials/django-file-and-image-uploads-tutorial

2. https://www.youtube.com/watch?v=aNk2CAkHvlE

Export CSV
3. https://www.endpoint.com/blog/2012/02/22/dowloading-csv-file-with-from-django