# Installation of Django

Prerequisites: Python 

After control the version of the python is valid, the virtual environment set up for the project.
The virtual environment is useful to create at the beginning of every projects to sustain a clear working area.
* The virtual env. is set.
* Django installation with version >=3.2, <3.3. It is necessary to work on the project.

![image](https://user-images.githubusercontent.com/75537017/162815517-957a6583-aa69-41d9-8e83-a2ced93665eb.png)

* Run server in Django

This gives users to understand that the all needs are completed to start a project.

The starting development server: http://127.0.0.1:8000/

* Views

With creation of view, the web application view is set according to the project needs.
For applying, under the directory of project root folder user should create a "views.py" folder.

```
from django.http import HttpResponse
HTML_STRING = """
<h1>Hello WORLD</h1>
"""
def home_view(request):
   return HttpResponse(HTML_STRING)
```
* URLs

URLs are used to connect views with web page.
Each URL define different page link to use on the project.

```
from django.contrib import admin
from django.urls import path
from .views import home_view

urlpatterns = [
    path('', home_view), 
    path('admin/', admin.site.urls),
]
```
* Extending view by using database


# PostgreSQL migration on Django
* Setting database

open pgAdmin4

Click server, and choose PostgreSQL version

* Create a database
name the database

* switch sqlite to PostgreSQL

open **settings.py**
```
DATABASES = {
  'default': {
     'ENGINE': 'django.db.backends.postgresql_psycopg2',
     'NAME': 'dbtest', # name of the database
     'USER': 'postgres',
     'PASSWORD': '1234', # password of the user
     'HOST': '127.0.0.1',
     'PORT': '5432',
    }
}
```

* create a table under directory **models.py**

```
from Django.db import models

class Space(models.Model):
   title = models.CharField(max_length = 80)
   content = models.TextField()
```

* register the application

Under directory of **settings.py**
INSTALLED_APPS dictionary should be updated with the database name.

* installation of **psycopg2**

The problem with this error is you haven’t installed the library called “psycopg2” This is the library or database connector making Django and PostgreSQL can talk to each other.
```
pip install psycopg2-binary
```
* make migrations
```
python manage.py makemigrations
python manage.py migrate
```
## Templates
* Base template

* Custom forms

* Sidebar

## Registration & Log in and Logout pages


# Advance exercise: 