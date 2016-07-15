Create your models as per your requirements

```
from __future__ import unicode_literals

from django.db import models

class Job(models.Model):
	title = models.CharField(max_length=100, db_index=True)
	description = models.TextField(null=True)
	mission = models.TextField(null=True)
	category = models.CharField(max_length=100, null=True)
	location = models.CharField(max_length=100, null=True)
	posted = models.DateField(blank=False, null=False)
	created = models.DateTimeField(db_index=True, auto_now_add=True)
	is_active = models.BooleanField('Is Active', default=True)
	tasks = models.ForeignKey(Task, on_delete=models.CASCADE)
	skills = models.ManyToManyField(Skill)
    
	def __unicode__(self):
		return '%s' % self.title

class Task(models.Model):
	title = models.CharField(max_length=100, db_index=True)
	due_date = models.DateTimeField('Due Date')

	def __unicode__(self):
		return '%s' % self.title

class Skill(models.Model):
	title = models.CharField(max_length=100, db_index=True)

	def __unicode__(self):
		return '%s' % self.title
```