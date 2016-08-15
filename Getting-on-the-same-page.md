### If you have not completed the first section of the Django-Tutorial, but would like to continue with the Rest Framework part, run the following to get to the completed state of the initial tutorial

```sh
git clone https://github.com/TangentSolutions/Django-Tutorial.git
git reset --hard 8ccc192aa69d81c371918025ba0e1b0d0bc32685
virtualenv env
source env/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py loaddata hr/data/initial.json
python manage.py createsuperuser #Follow prompts for passwords etc.
python manage.py serve
```

### If you have completed the first part of the tutorial, run the following to make sure you are on the same version as the tutorial start point

> In your project root  

```sh
git reset --hard 8ccc192aa69d81c371918025ba0e1b0d0bc32685
virtualenv **YOUR_ENV_NAME**
source **YOUR_ENV_NAME**/bin/activate
python manage.py migrate
python manage.py loaddata hr/data/initial.json
python manage.py serve
```