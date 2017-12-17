## django 

1. Django 시작

```sh
# django 초기화
$ django-admin startproject mysite .
$ python manage.py startapp dbname
$ cd mysite
$ vi settings.py
```

```python
# mysite/settings.py
...
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'dbname',
]
...
```
2. 넣고 싶은 Table에 따라 model제작
```sh
$ cd ..
$ cd dbname
$ vi models.py
```
```python
# ./dbname/models.py
from django.db import models

class GO(models.Model):
   class Meta:
      db_table = 'go' # sql에 넣을때 지정해줄 table이름 
   GO     = models.CharField(max_length=20) # 넣고자하는 테이블의 column names 
   Pvalue = models.CharField(max_length=20)
   Odds   = models.CharField(max_length=20)
   name   = models.CharField(max_length=200)
   defin  = models.TextField()
```
```sh
$ vi admin.py
```
```python
# ./dbname/admin.py
from django.contrib import admin
from .models import GO

admin.site.register(GO)
```
```sh
$ cd ..
$ python3 manage.py makemigrations dbname
$ python3 manage.py migrate
$ python3 manage.py runserver 0.0.0.0:8888
```













```sh
$ vi urls.py
```
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('dbname/',include('dbname.urls')) # dbname app의 urls.py를 참고하라는 뜻이 된다. 
]
```
```sh
$ cd ..
$ cd dbname
$ vi 
```





