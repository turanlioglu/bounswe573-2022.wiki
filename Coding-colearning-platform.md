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

Throughout the semester, the platform appearance has changed, below you can find latest version.

* Home Page

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169689101-5924a765-e621-44f4-9e7a-e4e29d10f8cf.png">

* Registration Page

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169689121-ab68d6c9-fd54-474d-896e-6b164e3ad5af.png">

* Login Page 

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169689146-059fc7c7-1863-4915-b812-e7c30e4394dd.png">

Note: "Forget Password" linking is not working due to two-factor authentication of the gmail. I managed to apply without two-factor authentication, and with giving permission via gmail account. 
I will add demo to show, but in production version I ll cancel regarding gmail name-password need.

* Password Reset Page

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169689250-85ae0ca5-6708-42a7-8e28-43849419242b.png">

* Blog (Feed) Page

After login, user is directly see the feed page. Posts are ordered as their posting date, newest will be own top.

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169689351-9b51000c-6701-458e-8730-8edda30e7479.png">

* All posts that user created

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169690333-0842c651-3b07-47e4-8057-7857dc3550a8.png">


* Post Detail Page

With clicking "More" button in each posts in the feed page, the user is directed the detail page of that post.
As in this example, we see the user's post, so he/she can edit-delete post.
Additionally, we can see the "**post author**", "**posting date**", "**views count**".
Below the page, user can observe the comments written on the post.
Also, they can see similar posts with the actual post that they are looking.

Lastly, user can like the post with clicking "like" button.

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169689423-88404c0f-31e8-4fc4-b490-eb10aee1f8af.png">

> editing post

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169689930-38048d67-96c9-4a6c-b31b-60dad9f93c6a.png">

> deleting post

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169689952-fea4568f-47dd-4a4d-adec-773ed9d38ed5.png">

> liking and commenting

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169689976-97c4b873-d72e-4f45-8d0d-8bf4131f6fe9.png">

* Rooms Page

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169690001-bc4ea0c1-51ef-4392-b352-3281d3650baf.png">

* Room Detail Page

> Not enrolled

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169690025-f397ab80-eb88-4a14-a578-dc4bfaf2c743.png">

> Enrolled

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169690041-aca8991e-6c72-4490-a70e-c810520d6774.png">

"**Posting a new message**", "**Creating a new assignment**", "**Creating a new resource**"

> Posting page

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169690106-4803fa51-34eb-4377-bbb9-d0b53b9a5c0d.png">

> Creating a new assignment

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169690119-a2e28901-c3d3-4c33-9ff3-64d38617cfaa.png">

> Creating a new resource

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169690128-11b2f477-0186-4c70-bd03-d6041ee9dba7.png">

-----

* Assignment Detail Page
--Update and Delete button should be author specific, need to fix that problem.

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169690159-98cdbae1-5274-4f0a-94f8-39a931ed961d.png">


* Submitted Assignment Detail Page

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169690198-c2424ce3-df6b-47af-a01c-c2bbefd675fb.png">

* Grading Page

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169690235-33fbad06-b089-4380-9529-3faeed435e0b.png">
<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169690240-cac0ad18-a70a-4dc1-8420-cd9600e72e5d.png">

* Resource Page

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169690275-5b5fe626-5566-4c55-9fbe-eacdf2dd3d98.png">

* User Profile Update Page

<img width="1231" alt="image" src="https://user-images.githubusercontent.com/75537017/169690304-99de8d7f-04e2-4cb7-bd61-f23d777192a9.png">


# Demo

1 - 


