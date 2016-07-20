### Update the pip packages

Open the `requirements.txt` and add the following:

    django==1.9
    psycopg2
    djangorestframework==3.3.3
    django-rest-swagger

Run the pip installs for these packages

    pip install -r requirements.txt

### Add the packages to you project

Open up the `tangeneer/settings.py` file and add the following to `INSTALLED_APPS`

```
## 3rd party
'rest_framework',
'rest_framework_swagger',
```

### Add some Serializers

First up we're going to define some serializers. Let's create a new module named `hr/serializers.py` that we'll use for our data representations.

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

### Add some Views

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