## django 

1. table 준비

2. table 의 column 명에 따라서 model작성 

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





