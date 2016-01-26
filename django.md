## Django

Python Web Framework 一直是百花齐放的一种状态，当然其中也不乏Django、Flask这样的佼佼者。我对这些框架也都有涉猎，不过对于Django，也就在1.5版本的时候照着例子写过一点，并没有完整地写过项目。这次机缘巧合，也是项目进度问题，在Django 1.9 之际，打算重新开始，写点东西。

Web Framework 对比：

* Flask 一直是我的最爱，精简，插件多;Python-china的论坛也是Flask写的
* Django 给人一种笨重的感觉，还好插件多，Windows部署 及 SQLServer也比较好支持，我忍
* bottle 如果作者不是执着于它的精简，可能就没有Flask了，当然如果学习自己写一个框架，可以看看bottle的源码
* Tornado 一直是一个传说，并没有涉猎，大家可以自行参观
* web.py 天才的作品，当时学习过，但是时间久的都有点忘了，当时没有写wiki的习惯啦

### Django的安装

这里用的是Django 1.9.1 , 参照官方：　Django 1.9, 1.10	对应Python 2.7, 3.4, 3.5

> Django官网　[https://www.djangoproject.com](https://www.djangoproject.com)

> Python官网　[https://www.python.org](https://www.python.org)

> Django DOC [https://docs.djangoproject.com/en/1.9/](https://docs.djangoproject.com/en/1.9/)


### 教程

#### Creating a Project

```cmd
django-admin startproject site-name

cd site-name
python manage.py runserver

# or

python manage.py runserver 0.0.0.0:8000
```

> Projects vs. apps

> What’s the difference between a project and an app? An app is a Web application that does something – e.g., a Weblog system, a database of public records or a simple poll app. A project is a collection of configuration and apps for a particular website. A project can contain multiple apps. An app can be in multiple projects.

#### Creating a App

```
python manage.py startapp polls
```

```python
# polls/view.py

from django.http import HttpResponse


def index(request):
    return HttpResponse("Hello, world. You're at the polls index.")
```

```python
## create a new file: polls/urls.py

from django.conf.urls import url

from . import views

urlpatterns = [
    url(r'^$', views.index, name='index'),
]
```

```python
# site-name/urls.py
# include polls.urls

from django.conf.urls import include, url
from django.contrib import admin

urlpatterns = [
    url(r'^polls/', include('polls.urls')),
    url(r'^admin/', admin.site.urls),
]

```

#### Setup a database

这里着重讲下SQL SERVER 2012 的配置

> django-mssql　下载　[https://bitbucket.org/Manfre/django-mssql](https://bitbucket.org/Manfre/django-mssql)

* Install SQL Server Management Studio or manually install Microsoft Data Access Components (MDAC).先安装SQL Server 2012 Management studio
* Install django-mssql with your favorite Python package manager: pip install django-mssql

本来想讲下 django与Sql Server 的结合，但是发现 django-mssql 只更新到 1.7 版本 ，支持 django 1.7 
亲测 Django 1.9下面，会报错 ImportError: No module named 'django.db.backends.util'

请先关注 [https://bitbucket.org/Manfre/django-mssql](https://bitbucket.org/Manfre/django-mssql) 再更新