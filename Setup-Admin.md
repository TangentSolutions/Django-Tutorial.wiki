View the full Django docs for [Django Admin Site](https://docs.djangoproject.com/en/1.9/ref/contrib/admin/)

### Register your models in the Admin

Open up the `admin.py` file and add the following

```
from django.contrib import admin

from .models import *

admin.site.register(Task)
admin.site.register(Skill)
admin.site.register(Job)
```

### Pimp the admin interface

```
from django.contrib import admin

from .models import *

class TaskAdmin(admin.ModelAdmin):
	list_display = ('title', 'due_date')

class SkillAdmin(admin.ModelAdmin):
	pass

class JobAdmin(admin.ModelAdmin):
	list_display = ('title', 'category', 'is_active')
	list_filter = ('category',)
	ordering = ('-created',)

admin.site.register(Task, TaskAdmin)
admin.site.register(Skill, SkillAdmin)
admin.site.register(Job, JobAdmin)
```

[Next: Import Export Data](Import Export Data)