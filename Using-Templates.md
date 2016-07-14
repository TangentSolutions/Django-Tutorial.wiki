Based on the documentation from at [Django Tutorial 3](https://docs.djangoproject.com/en/1.9/intro/tutorial03/)

### Write some more views

Add the following views to the `hr/views.py` file

```
def detail(request, tangeneer_id):
	return HttpResponse("You're looking at Tangeneer %s." % tangeneer_id)
```

Link it to the `hr/urls.py` file

```
# ex: /hr/5/
url(r'^(?P<tangeneer_id>[0-9]+)/$', views.detail, name='detail'),
```

### Setup the templates folder structure

Create the folder structure and file

    hr/templates/hr/detail.html

Add the following code

```
<h1>Details</h1>

<p>{{tangeneer}}</p>
```

Update the `hr/views.py` to call the template

    from django.shortcuts import render

```
def detail(request, tangeneer_id):

	template = "hr/detail.html"

	context = {'tangeneer': 'Someones details'}

	return render(request, template, context)
```

> Note: This may not work if you have not added `'hr'` to `INSTALLED_APPS` in `settings.py`