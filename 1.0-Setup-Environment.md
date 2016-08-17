> Make sure you have pip and virtualenv installed

### Install pip and virtualenv

pip is a package management system used to install and manage software packages written in Python.

virtualenv is a tool to create isolated Python environments. 

#### Mac Users

	sudo easy_install pip
    sudo pip install virtualenv
    
#### Linux Users

	sudo apt-get install python-pip
	sudo apt-get install python-virtualenv
	
#### Windows Users

> ummmm, you have bigger problems to worry about :)
    
### Create a virtual environment

Start by creating a new folder and cc into that folder. Or clone from github.

    mkdir django-tutorial
    cd django-tutorial

If you did not clone a project from GitHub then use `git init` to initialise it.

Create an environment using `virtualenv`. 

    virtualenv env
    
> The `env` name can be anything and at any location such as `virtualenv ../venvs/django-basics/`

### Activate the environment

Run the following command to activate the environment

    source env/bin/activate
    
Add the env to the .gitignore file and some other basics

    /env
    *.pyc
    *.pyo
    .installed.cfg
    bin
    develop-eggs
    dist
    downloads
    eggs
    parts
    src/*.egg-info
    lib
    lib64

### Install required packages using pip

Create a file called `requirements.txt` and add the following packages to it

    django==1.9
    psycopg2
    
Run the following command to recursively `pip install` every package in the file

    pip install -r requirements.txt


[Next: Start new Project](Start new Project)