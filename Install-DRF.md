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
