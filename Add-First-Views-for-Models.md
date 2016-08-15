### Add Serializers

First we're going to define some serializers. 
> Serializers allow complex data such as querysets and model instances to be converted to native Python datatypes that can then be easily rendered into `JSON`, `XML` or other content types. Serializers also provide deserialization, allowing parsed data to be converted back into complex types, after first validating the incoming data.

Let's create a new module named `hr/serializers.py` that we'll use for our data representations.  

> High Level Serializers take only a Model as this is usually the main difference between different API endpoints.

```
from rest_framework import serializers
from hr.models import *
from django.contrib.auth.models import User, Group


class TaskSerializer(serializers.ModelSerializer):
    class Meta:
        model = Task


class SkillSerializer(serializers.ModelSerializer):
    class Meta:
        model = Skill


class JobSerializer(serializers.ModelSerializer):
    class Meta:
        model = Job


class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ('url', 'username', 'email', 'groups')


class GroupSerializer(serializers.ModelSerializer):
    class Meta:
        model = Group
        fields = ('url', 'name')
```

### Add Viewsets

Now that you have your serializers defined, setup your `ViewSets`

> A viewset holds a set of related views in a single class. A viewset provides actions such as `.list()` and `.create()`

Update `hr/views.py` file to contain

```python
from rest_framework import viewsets
from django.http import HttpResponse
from django.shortcuts import render
from .serializers import *
from .models import *
import datetime


class TaskViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows tasks to be viewed or edited.
    """
    queryset = Task.objects.all()
    serializer_class = TaskSerializer


class SkillViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows tasks to be viewed or edited.
    """
    queryset = Skill.objects.all()
    serializer_class = SkillSerializer


class JobViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows tasks to be viewed or edited.
    """
    queryset = Job.objects.all()
    serializer_class = JobSerializer


class UserViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows users to be viewed or edited.
    """
    queryset = User.objects.all().order_by('-date_joined')
    serializer_class = UserSerializer


class GroupViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows groups to be viewed or edited.
    """
    queryset = Group.objects.all()
    serializer_class = GroupSerializer

# Keep old views 
def index(request):
    return HttpResponse("Hello Tangeneers!")


def current_datetime(request):
    now = datetime.datetime.now()
    html = "<html><body>It is now %s.</body></html>" % now
    return HttpResponse(html)


def detail(request, tangeneer_id):

    template = "hr/detail.html"

    context = {'tangeneer': 'Someones details'}

    return render(request, template, context)
```

### Update your urls

Now we can direct the urls to our ViewSets

Open the `tangeneer/urls.py` file and update it to contain the following:

```
from django.conf.urls import include, url
from django.contrib import admin

# Import the rest framework's routers
from rest_framework import routers
# Import our views from our hr app
from hr import views

# Create a Rest Framework Router Instance
router = routers.DefaultRouter()

# Register all our API Endpoints to the Rest Router
router.register(r'tasks', views.TaskViewSet)
router.register(r'skills', views.SkillViewSet)
router.register(r'jobs', views.JobViewSet)
router.register(r'users', views.UserViewSet)
router.register(r'groups', views.GroupViewSet)

urlpatterns = [
    # Add our Rest Router to our Urls
    url(r'^', include(router.urls)),
    # Register the Rest Framework authentication
    url(r'^api-auth/', include('rest_framework.urls', namespace='rest_framework')),
    # Keep Our HR urls loaded
    url(r'^hr/', include('hr.urls')),
    # Keep Our Admin interface for CRUD value
    url(r'^admin/', admin.site.urls),
]
```

### Run the project

```sh
python manage.py runserver
```

And go to [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

You should see something like this:

```json
HTTP 403 Forbidden
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "detail": "Authentication credentials were not provided."
}
```

In the upper right corner, hit login and login with your superuser credentials.

If you then go to [http://127.0.0.1:8000](http://127.0.0.1:8000) You should see :
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "tasks": "http://127.0.0.1:8000/tasks/",
    "skills": "http://127.0.0.1:8000/skills/",
    "jobs": "http://127.0.0.1:8000/jobs/",
    "users": "http://127.0.0.1:8000/users/",
    "groups": "http://127.0.0.1:8000/groups/"
}
```
And when you click on the jobs url 'http://127.0.0.1:8000/jobs/'

```json
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "title": "PHP Integration",
            "description": "Integrate some work",
            "mission": "Be the best integrator",
            "category": "frontend",
            "location": "Midrand, Johannesburg",
            "posted": "2016-07-15",
            "created": "2016-07-15T12:45:39.327000Z",
            "is_active": true,
            "tasks": 1,
            "skills": [
                1
            ]
        }
    ]
}
```

We have now created API endpoints for our Models.