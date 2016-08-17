### Create your models

Setup your model requirements.

```
from __future__ import unicode_literals

from django.db import models

CATEGORY_CHOICES = (
	('frontend', 'Front End Developer'),
	('backend', 'Back End Developer'),
	('pm', 'Project Manager'),
	('analyst', 'Business Analyst'),
	('hr', 'HR Consultant'),
)

class Task(models.Model):
	title = models.CharField(max_length=100, db_index=True)
	due_date = models.DateTimeField('Due Date')

	def __unicode__(self):
		return '%s' % self.title

class Skill(models.Model):
	title = models.CharField(max_length=100, db_index=True)

	def __unicode__(self):
		return '%s' % self.title

class Job(models.Model):
	title = models.CharField(max_length=100, db_index=True)
	description = models.TextField(null=True)
	mission = models.TextField(null=True)
	category = models.CharField(max_length=255, db_index=True, choices=CATEGORY_CHOICES) # default="frontend", unique=True, 
	location = models.CharField(max_length=100, null=True)
	posted = models.DateField(blank=False, null=False)
	created = models.DateTimeField(db_index=True, auto_now_add=True)
	is_active = models.BooleanField('Is Active', default=True)
	tasks = models.ForeignKey(Task, on_delete=models.CASCADE)
	skills = models.ManyToManyField(Skill)
    
	def __unicode__(self):
		return '%s' % self.title
```

### Make and run the migrations

Firstly  make the migrations for your app.

    python manage.py makemigrations hr

Once you happy with the migrations created, run them

    python manage.py migrate

### Create a login user

    python manage.py createsuperuser

### Run the server

    python manage.py runserver

### Navigate to the admin site

    http://127.0.0.1:8000/admin/

[Next: Setup Admin](Setup Admin)