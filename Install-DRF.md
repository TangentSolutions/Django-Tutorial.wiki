### Update the pip packages

Open the `requirements.txt` and add the following:

    django==1.9
    psycopg2
    djangorestframework==3.3.3
    django-rest-swagger

Run the pip installs for these packages

    pip install -r requirements.txt

##### If you get an error from pip like
```sh
Error: pg_config executable not found.
```
It probably means that psycopg2 cannot be installed.  
To fix this:  
> On OSX:  
```sh
brew install postgresql
```
> On Linux:
```sh
sudo apt-get install libpq-dev python-dev
```

### Add the packages to you project

Open up the `tangeneer/settings.py` file and add the following to `INSTALLED_APPS`

```
## 3rd party
'rest_framework',
'rest_framework_swagger',
```

By default we are going to only allow administrators to view the api that we are creating so we add the following `REST_FRAMEWORK` settings

```
REST_FRAMEWORK = {
    'DEFAULT_PERMISSION_CLASSES': ('rest_framework.permissions.IsAdminUser',),
    'PAGE_SIZE': 10
}
```

[Next: Add First Views for Authentication](Add First Views for Authentication)