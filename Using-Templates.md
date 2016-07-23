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

### Add a template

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

### Add a base template

Create the file `hr/templates/base.html` with the following code:

```
<!DOCTYPE html>
<html lang="en">
  	<head>
	    <meta charset="utf-8">
	    <meta http-equiv="X-UA-Compatible" content="IE=edge">
	    <meta name="viewport" content="width=device-width, initial-scale=1">
	    <!-- The above 3 meta tags *must* come first in the head; any other head content must come *after* these tags -->
	    <title>HR</title>

	    <!-- Bootstrap -->
	    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css" integrity="sha384-1q8mTJOASx8j1Au+a5WDVnPi2lkFfwwEAa8hDDdjZlpLegxhjVME1fgjWPGmkzs7" crossorigin="anonymous">

	    <!-- HTML5 shim and Respond.js for IE8 support of HTML5 elements and media queries -->
	    <!-- WARNING: Respond.js doesn't work if you view the page via file:// -->
	    <!--[if lt IE 9]>
	      <script src="https://oss.maxcdn.com/html5shiv/3.7.2/html5shiv.min.js"></script>
	      <script src="https://oss.maxcdn.com/respond/1.4.2/respond.min.js"></script>
	    <![endif]-->
 	</head>
  	<body>	
		<div class="container">
	    {% block content %}
			
		{% endblock %}
		</div>

	    <!-- jQuery (necessary for Bootstrap's JavaScript plugins) -->
	    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
	    <!-- Include all compiled plugins (below), or include individual files as needed -->
	    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js" integrity="sha384-0mSbJDEHialfmuBBQP6A4Qrprq5OVfW37PRR3j5ELqxss1yVqOtnepnHVP9aJ7xS" crossorigin="anonymous"></script>
	</body>
</html>
```

### Use the base template

Modify the `hr/templates/hr/detail.html` file to use the `base.html` template

```
{% extends 'base.html' %}

{% block content %}
<h1>Details</h1>

<p>{{tangeneer}}</p>
{% endblock %}
```

[Next: Setup Models](Setup Models)