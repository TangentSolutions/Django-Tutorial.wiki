 ### Add views for the models

Open up the `hr/serializers.py` file and add the following

```
class TaskSerializer(serializers.ModelSerializer):

    class Meta:
        model = Task
```

Open up the `hr/views.py` file and add the following

```
class TaskViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows tasks to be viewed or edited.
    """
    queryset = Task.objects.all()
    serializer_class = TaskSerializer
```

Add the routing to the `tangeneer/urls.py` file

```
router.register(r'tasks', views.TaskViewSet)
```

### Run the project

You should now see the tasks end point

```
{
    "users": "http://127.0.0.1:8000/users/",
    "groups": "http://127.0.0.1:8000/groups/",
    "tasks": "http://127.0.0.1:8000/tasks/"
}
```