Follow the below and [The Django Tutorial](https://docs.djangoproject.com/en/1.9/intro/tutorial01/) which has a lot more details on every step.

    django-admin.py startproject tangeneer . 
    
> tangeneer all lowercase  
> note the . at the end: so it creates it in the current directory   

### Start a new app within the project

    python manage.py startapp hr

### Run the application

    python manage.py migrate
    python manage.py runserver

[Next: Write first View](Write first View)