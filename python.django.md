**django react, ssl**
```
server{
        # listen 8888;
        listen 8889 ssl;
        # proxy_ssl_server_name on;

        #ssl_password_file /etc/nginx/ssl/pw.txt;
        ssl_certificate /etc/nginx/ssl/cert.crt;
        ssl_certificate_key /etc/nginx/ssl/cert.key;

        ssl_session_timeout 5m;
        #ssl_protocols SSLv2 SSLv3 TLSv1;
        ssl_ciphers HIGH:!aNULL:!MD5;
        ssl_prefer_server_ciphers on;

        server_name tools.gnu.ac.kr;
        client_max_body_size 5000M;

        root /data;
        location /api {
                proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
                proxy_set_header Host $http_host;
                proxy_redirect off;
               if (!-f $request_filename) {
                        proxy_pass http://0.0.0.0:5000;
                        break;
                        }
                }
        location /static_django/ {
            alias /data/static/;
            #proxy_pass http://0.0.0.0:5000; # debug = False 하고 나서는 proxy_pass를 없애주자. 장고를 통해서 static을 서빙 안하기 때문이다
        }
        location /media/ {
            alias /data/media/;
            #proxy_pass http://0.0.0.0:5000; #
        }
        location / {
            root   /data/gnurdb/build;
            index  index.html index.htm;
            try_files $uri $uri/ /index.html;
        }

}
```
```
# SSL 설정하고 server nginx restart 시에 다음이 뜬다. 비번은 업체에 문의 !!! 
Enter PEM pass phrase:
```


**django, react, 하나의 포트**
```nginx
server{
        listen 8888;
        server_name thisApp;
        client_max_body_size 5000M;
        root /data;
        location /api {
                proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
                proxy_set_header Host $http_host;
                proxy_redirect off;
               if (!-f $request_filename) {
                        proxy_pass http://0.0.0.0:5000;
                        break;
                        }
                }
        location /static_django {
            root /data/static;
            proxy_pass http://0.0.0.0:5000; #
        }
        location /media {
            root /data/media;
            proxy_pass http://0.0.0.0:5000; #
        }
        location / {
            root   /data/reactapp/build;
            index  index.html index.htm;
            try_files $uri $uri/ /index.html;
        }

}
# /data/omics-react/build

#server {
#  listen 8888;
#  location / {
#    root   /data/gnurdb/build;
#    index  index.html index.htm;
#    try_files $uri $uri/ /index.html;
#  }
#}
```

```python
# setting.py

MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
MEDIA_URL = '/media/'
STATIC_ROOT = os.path.join(BASE_DIR, 'static')
FILE_UPLOAD_MAX_MEMORY_SIZE = 5242880000  # 5 MB
# STATIC_ROOT = os.path.join(BASE_DIR, 'static')
# STATIC_ROOT = '/static/'
STATIC_URL = '/static_django/'
print(BASE_DIR)

```

```python
# main:urls.py
from django.contrib import admin
from django.urls import path
from django.conf.urls import url, include
from app.views import Researcher_view
from rest_framework import routers
from django.contrib.staticfiles.urls import staticfiles_urlpatterns
from django.conf.urls.static import static
from django.conf import settings



router = routers.DefaultRouter()
router.register('Researcher', Researcher_view)

urlpatterns = [
    path('api/admin/', admin.site.urls),
    # url(r'^', include(router.urls)),
    path('api/', include(router.urls)),
    path('markdownx/', include('markdownx.urls')),
]

urlpatterns += staticfiles_urlpatterns()
urlpatterns += static(settings.MEDIA_URL,
                      document_root=settings.MEDIA_ROOT)
urlpatterns += static(settings.STATIC_URL,
                              document_root=settings.STATIC_ROOT)

print(urlpatterns)
```


**login 구현**
```
# https://developer0809.tistory.com/98
conda install -yc conda-forge django-allauth
conda install -yc conda-forge  django-rest-auth
conda install -yc conda-forge django-cors-headers
conda install -yc conda-forge django-filter
conda install -yc conda-forge djangorestframework
```

****
**error**
```
# ValueError: The field admin.LogEntry.user was declared with a lazy reference to 'recommend.authuser', but app 'recommend' doesn't provide model 'authuser'
# https://stackoverflow.com/questions/50324561/valueerror-the-field-admin-logentry-user-was-declared-with-a-lazy-reference/65112242
# 연관된 admin이나 폼을 모두 코멘트 아웃 하고
# comment AUTH_USER_MODEL in settings.py so it points to default User model
python manage.py migrate auth zero
# uncomment to be AUTH_USER_MODEL='recommend.AuthUser'
python manage.py migrate auth
python manage.py migrate appname 
python manage.py migrate 
```

**patch**
```
안녕하세요. 여기저기 헤매다가 질문을 올립니다. 
DRF로 API만들고 React로 API를 불러서 화면에 띄우고 입력받은 데이터를 DRF에 axios로 업데이트를 하는 구성을 만들고 있습니다. ModelViewSet을 써서 view를 구성했더니 별 무리없이 axios.patch로 입력받은 값을 디비에 업데이트하는게 가능했습니다. 
조금 다른 니즈가 있어서 웹에서 axios로 업데이트 하는게 아니라, 파이썬에서 requests 모듈을 써서 똑같이 patch로 디비값을 업데이트 하려니 Method Not Allowed 가 뜹니다. 
파이썬에서 쓰는 requests모듈과 리엑트의 axios가 하는일이 다른건지요. 파이썬에서 patch를 통해 업데이트를 하려면 어떤 방법을 써야할까요 
미리 감사드립니다.
```
```
알아냈습니다. ;; axios에서는 url을 ~~~~/?auto_id=1이렇게 주고 param을 줘도 큰 문제가 없었는데 python requests에서는 url 을 ~~~~/1/ 이런모양으로 주고 param을 줘야하는것이군요! https://www.django-rest-framework.org/tutorial/6-viewsets-and-routers/?fbclid=IwAR2DthW_8vfuzb3WZXcePoQcuqtkw5eDaY8YCxykZONrjg5AfKxWtjOeDDk
```


**django debug=false 설정을 위한 static 세팅 확인**



**django api setting**

https://www.django-rest-framework.org/#installation

```
# cors
conda install -yc conda-forge django-cors-headers
```
```
INSTALLED_APPS = (
    ...
    'corsheaders',
    ...
)
MIDDLEWARE_CLASSES = (
    ...
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.common.CommonMiddleware',
    ...
)
```


**django 3 suit install**
```
> pip install https://github.com/darklow/django-suit/tarball/v2
```
**대용량파일허용**
```config
# nginx.config
...
client_max_body_size 5000M;
...
```
```python
# django setting.py

MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
MEDIA_URL = '/media/'
STATIC_ROOT = os.path.join(BASE_DIR, 'static')
FILE_UPLOAD_MAX_MEMORY_SIZE = 5242880000  # 5 MB
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 10
}

FILE_UPLOAD_MAX_MEMORY_SIZE = 5242880000 # 5 MB

```
```sh
$ service nginx reload
```


**장고,gunicorn,nginx**

project명 : RNAseqDB

```python
# urls.py
# static 을 gunicorn이 불러오려면 이런 설정이 필요 
from django.contrib.staticfiles.urls import staticfiles_urlpatterns
from django.conf.urls.static import static
from django.conf import settings

...

urlpatterns += staticfiles_urlpatterns()
urlpatterns += static(settings.MEDIA_URL,
                      document_root=settings.MEDIA_ROOT)
```
```sh
# settings.py
# wsgi 할려면 static 설정해야함 
echo "STATIC_ROOT = os.path.join(BASE_DIR, 'static')" >> RNAseqDB/settings.py
python manage.py collectstatic
```
```sh
drwxr-xr-x 5 root root     160 Jul  1 03:31 ./
drwxr-xr-x 6 root root     149 Jul  1 03:22 ../
drwxr-xr-x 2 root root       6 Jul  1 03:31 .empty/
drwxr-xr-x 4 root root     203 Jul  1 03:19 RNAseqAPI/
drwxr-xr-x 3 root root     117 Jul  1 03:19 RNAseqDB/
-rw-r--r-- 1 root root    1045 Jul  1 03:19 csv2sql.py
-rw-r--r-- 1 root root 3760128 Jul  1 03:19 db.sqlite3
-rw-r--r-- 1 root root     540 Jul  1 03:19 manage.py
-rw-r--r-- 1 root root 4986701 Jul  1 03:19 sarco_count.pk
/data/RNAseqDB/RNAseqDB# gunicorn --bind 0.0.0.0:8000 RNAseqDB.wsgi
```

* nginx 는 flask 방식을 따르면 된다. 
```sh
server{
        listen 8888;
        server_name thisApp;
        client_max_body_size 5000M;
        root /data/forestDB;
        location / {
                proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
                proxy_set_header Host $http_host;
                proxy_redirect off;
               if (!-f $request_filename) {
                        proxy_pass http://0.0.0.0:5000;
                        break;
                        }
                }
        location /static{
            alias /data/forestDB/static;
            proxy_pass http://0.0.0.0:5000; #
        }
        location /media{
            alias /data/forestDB/media;
            proxy_pass http://0.0.0.0:5000; #
        }
}
```

**장고아파치연동**
* 장고 view 에서 불러오는 기본 데이터들은 (csv같은것) 은 절대경로로 불러와야함.
* upload 하는 static folder같은건 chmod 777 해주삼 
* 특히 apache 가 접근할 static폴더에 꼭 chmod 777
* DB 파일들이 있는 basedir 도 꼭 chmod 777, 파일들도 해야하는지는 잘 모르지만 에러나면 해보길.
* apache2 설치
* 아파치 실행하면서 나는 에러들은 cat /var/log/apache2/error.log
* apt-get install libapache2-mod-wsgi-py3 
* 접속되는지 확인. 일단 80 포트 기본으로 쓸 거기 때문에 8888으로 바꾸는 짓을 하지말자
* 기본 접속 포트 바꾸는 것은 /etc/apache2/ports.conf에 있다. Listen 어쩌고.. 
* /etc/apache2/sites-available/ 에 아파치 호스팅의 기본설정이 있다. 
* pglhome.conf 같은걸 만들어놓고
```sh
> a2dissite 000-default # 기본 접속 화면을 금지 시킴.  
> a2ensite pglhome      # 우리가 원하는 장고를 맵핑 시킬 콘피그 
```
* 하면 pglhome.conf의 설정으로 아파치가 시작되게 된다. 
* 그러므로 pglhome.conf를 설정해야한다. 

```sh 
# pglhome.conf
<VirtualHost *:80>
        WSGIDaemonProcess pgl.gnu.ac.kr threads=10 python-home=/home/k821209/PGL_page/:/usr/local/lib/python3.5/dist-packages/
        WSGIProcessGroup pgl.gnu.ac.kr
        WSGIScriptAlias / /home/k821209/PGL_page/pgl/wsgi.py process-group=pgl.gnu.ac.kr


        <Directory /home/k821209/PGL_page/pgl/>
                <Files wsgi.py>
                        Require all granted
                </Files>
        </Directory>

        Alias /files/ /home/k821209/PGL_page/files/
        Alias /static/ /home/k821209/PGL_page/static/
        <Directory /home/k821209/PGL_page/files>
            Require all granted # 최신버전은 꼭 이렇게 해줘야함 allow 어쩌고 하는건 옛버
        </Directory>
        <Directory /home/k821209/PGL_page/static> # 앞으론 여기다 결과파일을 집적하고 불러온다. 
            Require all granted
        </Directory>
</VirtualHost>
```
* static을 BASE_DIR에 잘 붙여놓고 아파치로 지정해줬다면, python3 manage.py collectstatic 실행. 그럼 admin도 static으로 들어감
* 참고 : https://django.readthedocs.io/en/1.3.X/howto/deployment/modwsgi.html#serving-the-admin-files




**Link to self **
```python
<a class="item" href="{% url 'network:index' %}" target="_blank"> # network 라는 이름은 url에 정의 되어 있음 
                    <button class="ui fluid button">
                        LINK
                    </button>
                </a>
```

**Multiple DB**

```python
# setting.py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
               },
    'soyped': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'soyped.sqlite3'),
               },
    'lemna_tandemDB': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'lemna_tandemDB.sqlite3'),
               },
}
DATABASE_ROUTERS = ['lemna_tandem.router.lemna_Router','SoyPed.router.SP_Router']

# router.py # in app directory
class lemna_Router(object):
    def db_for_read(self, model, **hints):
        "Point all operations on SoyPed models to 'soyped'"
        if model._meta.app_label == 'lemna_tandem':
            return 'lemna_tandemDB'
        return None # 이게 꼭 넌이 되어줘야한다.. 그래야 아닐경우 다음 항목으로 넘어간다... 이런젠장할 이것때문에 내가 

    def db_for_write(self, model, **hints):
        "Point all operations on SoyPed models to 'soyped'"
        if model._meta.app_label == 'lemna_tandem':
            return 'lemna_tandemDB'
        return None # None 으로 안해주고 default로 돌리면 다음 라우터가 일을 못한다. 무조건 None을 하고 setting.py 순서상 마지막 router에는 default return을 해줘도 된다 

    def allow_relation(self, obj1, obj2, **hints):
        "Allow any relation if a both models in chinook app"
        if obj1._meta.app_label == 'lemna_tandem' and obj2._meta.app_label == 'lemna_tandem':
            return True
        # Allow if neither is chinook app
        elif 'lemna_tandem' not in [obj1._meta.app_label, obj2._meta.app_label]:
            return True
        return None

    def allow_migrate(self, db, app_label, model_name=None, **hints):
        """
        Make sure the auth app only appears in the 'auth_db'
        database.
        """
        if app_label == 'lemna_tandem':
            return db == 'lemna_tandemDB'
        return None
    def allow_syncdb(self, db, model):
        if db == 'lemna_tandemDB' or model._meta.app_label == "lemna_tandem":
            return False # we're not using syncdb on our legacy database
        else: # but all other models/databases are fine
            return True
```


https://beomi.github.io/python/2017/02/08/Setup-SocialAuth-for-Django.html

**Build DB**
```sh
django-admin startproject mysite .
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
manage.py flush --database DB_NAME # 디비 날리기
# DB작성시작. 
python manage.py startapp blog # 이후 mysite/setting.py INSTALLED_APP 에 blog 추가
```
*urls*
> mysite/urls.py 에 다음을 추가 
```python 
url(r'^blog/', include('blog.urls'))
path('kkd2/',include('kkd2.urls'))
```
blog/urls.py 에 다음을 추가
```python
from django.conf.urls import url
from . import views
urlpatterns = [
    url(r'^$', views.post_list, name='post_list'),
    
]
```

*view*
> blog/view.py 에 다음을 추가. 
```python
def post_list(request):
        return render(request, 'blog/post_list.html', {}) 
# url에서 view.post_list를 부르면 blog/post_list.html을 부른다. 부를때 {}안에 변수를 보내준다. 해당 변수는 model.py 에서 가져오게됨.  
```
```python
from django.shortcuts import render
from .models import DBmodel
def index(request):
        DBex    = DBmodel.objects.order_by('?')[0:2] # 렌덤으로 클레스를 가져온다. 
        return render(request, 'CreDB/index.html', {'DBex' : DBex}) # 렌덤으로 가져온 클레스를 html로 보낸다. 
```
>>model class field값 가져오기.
```python
...
DBex          = DBmodel.objects.order_by('?')[0] # 하나만 선택해놨음. 
final_comp_ex = final_comp.objects.get(transcriptname=DBex.genename) # DBex 라는 모델 클레스의 genename 필드의 값을 가져와라. 
...
```
>>form class field값 가져오기 
```python
class NameForm_plain(forms.Form): # view 안에서 그냥 선언을 함. 
    transcript_name = forms.CharField(label='transcript name', max_length=50)
def index(request):
        DBex          = DBmodel.objects.order_by('?')[0]
        final_comp_ex = final_comp.objects.get(transcriptname=DBex.genename)
        if request.method=='POST':
            form = NameForm_plain(request.POST)
            if form.is_valid():
                query = form.cleaned_data['transcript_name'] # 쿼리라는 변수에 폼에서 받은 값을 넣어준다. 클레스의 변수명이 딕셔너리의 키값으로 변신한것에 주목. 모델 클레스와 다르다.
...
```
>>검색버튼 넣기
```python
from django.shortcuts import render
from django import forms
from .models import DBmodel
class NameForm(forms.ModelForm):
    class Meta:
        model = DBmodel
        fields = ('genename',)
def index(request):
        DBex       = DBmodel.objects.order_by('?')[0]
        if request.method=='POST':
            form = NameForm(request.POST)
            if form.is_valid():
                query = form.cleaned_data['genename']
                DBex = DBmodel.objects.get(genename=query)
                form = NameForm()
                return render(request, 'CreDB/index.html', {'DBex' : DBex, 'form': form})
                #return redirect('',query=genename)
        else:
            form = NameForm()
            return render(request, 'CreDB/index.html', {'DBex' : DBex, 'form': form})
```
```html
#검색버튼을 넣을자리에
<form method=POST>
{% csrf_token %}
{{form}}
<input type="submit" value="Submit"/>
</form>
```

*model*
> blog/model.py 에 다음을 추가
```python
# model.py
class Post(models.Model):
        author = models.ForeignKey('auth.User')
        title = models.CharField(max_length=200)
        text = models.TextField()
        created_date = models.DateTimeField(
                default=timezone.now)
        published_date = models.DateTimeField(
                blank=True, null=True
        def publish(self):
            self.published_date = timezone.now()
            self.save()
        def __unicode__(self):  # __str__ 대신에 이렇게 해준다. 
            return self.title
```
모델을 작성하고는 꼭
```sh
# 사후에 모델에 field를 추가하더라도, 다음을 실행해주면된다. 필드를 추가했을 때 디폴트 값을 주라고 경고를 줄것인데, 암것이나주면된다. 
python manage.py makemigrations blog 
python manage.py migrate blog
```
```python
# app/admin.py
from django.contrib import admin
from .models import DBmodel
admin.site.register(DBmodel)
```

> 원하는 테이블을 모델에 쑤셔넣을때 개인적으로는 스크립트를 짜는게 편한듯. 
```sh
# django script running 
./manage.py shell < myscript.py
# 혹은
./manage.py shell
>>> execfile('myscript.py')
```
>> myscript.py
```python
from CreDB.models import DBmodel
file_in = 'all.merged.bam.transcripts.all.txt'
for line in open(file_in):
    cell = line.strip().split('\t')
    DBmodel.objects.create(genename=cell[0], cov_1x=cell[1], cov_10x=cell[2], cov_30x=cell[3],depth_ratio=cell[4],depth=cell[5],match=cell[6],match_ratio=cell[7])
posts = DBmodel.objects.all()
for post in posts:
    post.publish()
```

>사후에 필드를 추가했을때
```python
# 다음을 알아서 루프를 돌리든 함. 
DBmodel.object.filter(genename="name").update(newfield="ATGC")
```

*html*
>css #~/static/css/CreDB.css 라는 파일을 만든다. 
```css
#table 형식 테이블을 넣을때는 이걸로 고정하는게 좋은듯. 
table {
       width: 60%;
      }
td, th {
        border: 2px solid #dddddd;
        text-align: left;
        padding: 8px;
       }
tr:nth-child(even) {
                   background-color: #dddddd;
                   }
#body 폰트 및 기타등등
body {
     font-family: "Times New Roman", Times, serif;
     padding-left: 15px;
     }
# 기타등등 많은것들은 w3school가면 많음. 
``` 
```html
# css를 적용하려면 다음 항목이 들어가야한다. 
{% load staticfiles %}
<html>
<head>
<link rel="stylesheet" href="{% static 'css/CreDB.css' %}">
</head>
```
```html
#가로줄 넣을때
<hr style="border: dotted 2px gray;">
#테이블만들때
<table>
         <tr>
          <th>Cov.1x</th>
          <th>Cov.10x</th>
          <th>Cov.30x</th>
          <th>Depth.ratio</th>
          <th>Cov.1x.match</th> # table header
         </tr>
         <tr>
          <td>{{DBex.cov_1x}}</td>
          <td>{{DBex.cov_10x}}</td>
          <td>{{DBex.cov_30x}}</td>
          <td>{{DBex.depth_ratio}}</td>
          <td>{{DBex.match_ratio}}</td> # table values
        </table>
```
```html
# 글상자 (시퀀스 상자)
<textarea cols="100" rows="5">
        {{DBex.CDS}}
</textarea>
```


```sh
# 수정사항 반영
python manage.py makemigrations blog 
# 수정사항 적용
python manage.py migrate blog
# 관리자 아이디 파기. 
python manage.py createsuperuser
```





한글 입력문제 (python2)
```python
# model.py
class Post(models.Model):
        author = models.ForeignKey('auth.User')
        title = models.CharField(max_length=200)
        text = models.TextField()
        created_date = models.DateTimeField(
                default=timezone.now)
        published_date = models.DateTimeField(
                blank=True, null=True)

        def publish(self):
            self.published_date = timezone.now()
            self.save()

        def __unicode__(self):  # __str__ 대신에 이렇게 해준다. 
            return self.title

```

**basic commands**
```sh
# run server
~/django/mysite$ python manage.py runserver 0.0.0.0:8000
# build webapp named "polls"
~/django/mysite$ python manage.py startapp polls
# configure webapp
~/django/mysite/polls$ vi models.py 
# migration of webapp
~/django/mysite$ python manage.py makemigrations polls
# migration
~/django/mysite$ python manage.py sqlmigrate polls 0001
~/django/mysite$ python manage.py migrate
```

```python
# edit the "poll/model.py"
from django.db import models
class Question(models.Model):
    question_text = models.CharField(max_length=200)
    pub_date = models.DateTimeField('date published')


class Choice(models.Model):
    question = models.ForeignKey(Question)
    choice_text = models.CharField(max_length=200)
    votes = models.IntegerField(default=0)
```
- model.Model은 클레스 변수들을 가지고 있음, 각 변수들은 데이터베이스의 Field에 해당함.
- model.CharField : 문자로 구성된 필드
- model.DateTimeField : 날짜 시간 필드
- 변수명이 주로 각 필드명이 됨. 필드명을 지정해주려면 models.DateTimeField('date published') 과 같이 첫번째 입력값으로 지정해줌
- models.CharField(max_length=200) 의 경우는 max_length값을 지정해줘야함 (필수). 
- models.DecimalField(max_digits=4, decimal_places=3) : 숫자 필드. 해당 케이스는 1.000 같은 수가 해당
- models.TextField() : 글류. 시퀀스 박으면 딱. 
```sh 
# app migration (make)
~/django/mysite$ python manage.py makemigrations polls
# migration run
~/django/mysite$ python manage.py migrate
```

django에서는 class myname(model.Model): 과 같은 모양을 많이 쓰게 되는데 model.Model이라는 class를 내가 지정한 클레스 이름으로 불러온뒤에 model.Model에 있는 변수들을 설정하는 작업을 하는 것이라고 이해하는 것이 편하다. 