
### Add some Serializers

First up we're going to define some serializers. 
> Serializers allow complex data such as querysets and model instances to be converted to native Python datatypes that can then be easily rendered into `JSON`, `XML` or other content types. Serializers also provide deserialization, allowing parsed data to be converted back into complex types, after first validating the incoming data.

Let's create a new module named `hr/serializers.py` that we'll use for our data representations.

```
from django.contrib.auth.models import User, Group
from rest_framework import serializers


class UserSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = User
        fields = ('url', 'username', 'email', 'groups')


class GroupSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Group
        fields = ('url', 'name')
```

### Add Viewsets

> A viewset holds a set of related views in a single class. A viewset provides actions such as `.list()` and `.create()`

Add the following code to the `hr/views.py` file

```
from django.contrib.auth.models import User, Group
from rest_framework import viewsets
from serializers import *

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

### Update your urls

Open the `tangeneer/urls.py` file and add in this code

```
from rest_framework import routers
from hr import views
```
and 
```
router = routers.DefaultRouter()
router.register(r'users', views.UserViewSet)
router.register(r'groups', views.GroupViewSet)
```
and
```
url(r'^', include(router.urls)),
url(r'^api-auth/', include('rest_framework.urls', namespace='rest_framework'))
```

### Run the project

    python manage.py runserver