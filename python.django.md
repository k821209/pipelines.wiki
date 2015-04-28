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



