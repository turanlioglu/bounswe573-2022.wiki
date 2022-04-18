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

The frame for all pages in the application. It sets the top navigation bar, the site footer, and provides a body canvas for any page to customize. By using the base template we can ensure a standard look and feel without having to duplicate HTML code.

* Custom forms

Django provides a range of tools and libraries to help you build forms to accept input from site visitors, and then process and respond to the input.

Django handles three distinct parts of the work involved in forms:

> preparing and restructuring data to make it ready for rendering
> creating HTML forms for the data
> receiving and processing submitted forms and data from the client

It is possible to write code that does all of this manually, but Django enables to use forms more easier way.

* Sidebar

For ease the navigation to users to find the page easier.

## Pages

* Home Page with sidebar

![Colearn_HomePage](https://user-images.githubusercontent.com/75537017/163858736-7ac068e1-e780-41c4-b3e0-44fee6bdc29b.png)

* Registration Page

![CoLearn_RegistrationPage](https://user-images.githubusercontent.com/75537017/163858932-182e6bb8-9cb4-40b8-8caf-88fa347238be.png)

* Login Page

![CoLearn_LoginPage](https://user-images.githubusercontent.com/75537017/163859015-f0125bc7-afd2-43ed-a9f0-79ade28a5c5c.png)

* Create Space Page (will add this create feature in the Home Page)

![CoLearn_CreateSpacePage](https://user-images.githubusercontent.com/75537017/163859488-c5f8c684-0375-4c32-9e46-1544cf1d247e.png)

* Spaces Page

Currently, the base is ready which has not information. 
It is done for practicing purposes.

![CoLearn_SpacesPage](https://user-images.githubusercontent.com/75537017/163859741-f6023940-2afe-4253-a68f-7fdb369726f6.png)

Note: All of the pages are set as a base template. Continuously upgraded throughout the project.




