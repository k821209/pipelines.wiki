**basic commands**
```sh
# run server
~/django/mysite$ python manage.py runserver 0.0.0.0:8000
# build webapp named "polls"
~/django/mysite$ python manage.py startapp polls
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
model.Model은 클레스 변수들을 가지고 있음, 각 변수들은 데이터베이스의 Field에 해당함.
model.CharField : 문자로 구성된 필드
model.DateTimeField : 날짜 시간 필드
변수명이 주로 각 필드명이 됨. 필드명을 지정해주려면 models.DateTimeField('date published') 과 같이 첫번째 입력값으로 지정해줌
models.CharField(max_length=200) 의 경우는 max_length값을 지정해줘야함 (필수). 

```sh 
# app migration (make)
~/django/mysite$ python manage.py makemigrations polls
# migration run
~/django/mysite$ python manage.py migrate
```
