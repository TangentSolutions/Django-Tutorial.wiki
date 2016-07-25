### Add some Serializers

First up we're going to define some serializers. 
> Serializers allow complex data such as querysets and model instances to be converted to native Python datatypes that can then be easily rendered into `JSON`, `XML` or other content types. Serializers also provide deserialization, allowing parsed data to be converted back into complex types, after first validating the incoming data.

Let's create a new module named `hr/serializers.py` that we'll use for our data representations.

```
from rest_framework import serializers
from hr.models import *

class TaskSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Task

class SkillSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Skill

class JobSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Job

```

### Add Viewsets

Now that you have your serialization defined, setup your `ViewSets`

> A viewset holds a set of related views in a single class. A viewset provides actions such as `.list()` and `.create()`

Add the following code to the `hr/views.py` file

```
from serializers import *
from models import *
```

and 

```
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

```

### Update your urls

Now we can direct the urls of our ViewSets

Open the `tangeneer/urls.py` file and add in this code

```
from rest_framework import routers
from hr import views
```
and 
```
router = routers.DefaultRouter()
router.register(r'tasks', views.TaskViewSet)
router.register(r'skills', views.SkillViewSet)
router.register(r'jobs', views.JobViewSet)
```
and
```
url(r'^', include(router.urls)),
url(r'^api-auth/', include('rest_framework.urls', namespace='rest_framework'))
```

### Run the project

    python manage.py runserver

### Setup end points for `User` and `Group`

While we are here, we may as well setup the authentication end points.

In `hr/serializers.py` add the following code:

```
from django.contrib.auth.models import User, Group
```

and 

```
class UserSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = User
        fields = ('url', 'username', 'email', 'groups')


class GroupSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Group
        fields = ('url', 'name')
```

In `hr/views.py` add the following code:

```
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
```

In `hr/urls.py` add the following code:

```
router.register(r'users', views.UserViewSet)
router.register(r'groups', views.GroupViewSet)
```
