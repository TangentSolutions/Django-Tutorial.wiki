### Open up the `hr/views.py` file

Add the following code

```
from django.http import HttpResponse
import datetime

def index(request):
    return HttpResponse("Hello Tangeneer!")

def current_datetime(request):
    now = datetime.datetime.now()
    html = "<html><body>It is now %s.</body></html>" % now
    return HttpResponse(html)
```

### Create the urls file `hr/urls.py`

Add the following code

```
from django.conf.urls import url

from . import views

urlpatterns = [
	url(r'^$', views.index, name='index'),
	url(r'^datetime/$', views.current_datetime, name='current_datetime'),
]
```

### Link the app urls to the project urls

Open up the file `tangeneer/urls.py` and modify it to include:

```
from django.conf.urls import include, url
from django.contrib import admin

urlpatterns = [
	url(r'^hr/', include('hr.urls')),
	url(r'^admin/', admin.site.urls),
]
```

With the above setup you can visit the following urls:

    http://127.0.0.1:8000/hr/
    http://127.0.0.1:8000/hr/1/

[Next: Using Templates](Using Templates)