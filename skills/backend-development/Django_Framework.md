---
topic: "Django Web Framework for Python"
created: "2026-05-05"
tags: ["django", "python", "backend", "framework", "web"]
---

# Django Framework

Django is a high-level Python web framework that encourages rapid development and clean, pragmatic design. It's widely used for building robust web applications and APIs.

## Why Django?

- **Batteries Included**: Comes with most features you need (ORM, admin, authentication)
- **Rapid Development**: Build applications quickly with conventions
- **Security**: Built-in protections against common vulnerabilities
- **Scalable**: Powers some of the world's largest websites
- **Great Documentation**: One of the best-documented frameworks
- **Active Community**: Large ecosystem of packages and tools
- **MTV Architecture**: Model-Template-View separation of concerns

## Key Features

- **ORM**: Object-relational mapping for database operations
- **Admin Panel**: Auto-generated admin interface for data management
- **Authentication**: Built-in user authentication system
- **Forms**: Form handling and validation
- **Middleware**: Request/response processing pipeline
- **URL Routing**: Flexible URL configuration
- **Testing Framework**: Built-in testing support
- **Caching**: Multiple caching backends

## Installation & Setup

```bash
# Install Django
pip install django

# Create project
django-admin startproject myproject
cd myproject

# Create app
python manage.py startapp myapp

# Run development server
python manage.py runserver
```

## Project Structure

```
myproject/
├── myproject/
│   ├── __init__.py
│   ├── settings.py      # Configuration
│   ├── urls.py          # URL routing
│   └── wsgi.py          # WSGI config
├── myapp/
│   ├── migrations/      # Database migrations
│   ├── __init__.py
│   ├── admin.py         # Admin interface
│   ├── apps.py          # App configuration
│   ├── models.py        # Database models
│   ├── tests.py         # Tests
│   ├── urls.py          # App URLs
│   ├── views.py         # View logic
│   └── serializers.py   # (For APIs)
└── manage.py
```

## Models

```python
# models.py
from django.db import models

class User(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return self.name

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['-created_at']
    
    def __str__(self):
        return self.title
```

## Views & URLs

### Function-Based Views
```python
# views.py
from django.http import JsonResponse
from django.shortcuts import get_object_or_404
from .models import User

def get_users(request):
    users = User.objects.all()
    return JsonResponse({
        'users': list(users.values())
    })

def get_user(request, user_id):
    user = get_object_or_404(User, id=user_id)
    return JsonResponse({
        'id': user.id,
        'name': user.name,
        'email': user.email
    })
```

### Class-Based Views
```python
from django.views import View
from django.http import JsonResponse
from django.views.decorators.http import require_http_methods

class UserView(View):
    def get(self, request, user_id=None):
        if user_id:
            user = get_object_or_404(User, id=user_id)
            return JsonResponse({'user': {
                'id': user.id,
                'name': user.name
            }})
        else:
            users = User.objects.all()
            return JsonResponse({'users': list(users.values())})
    
    def post(self, request):
        data = json.loads(request.body)
        user = User.objects.create(
            name=data['name'],
            email=data['email']
        )
        return JsonResponse({'user': {
            'id': user.id,
            'name': user.name
        }}, status=201)
```

### URL Routing
```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('users/', views.get_users, name='users-list'),
    path('users/<int:user_id>/', views.get_user, name='user-detail'),
]

# Project urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include('myapp.urls')),
]
```

## Django REST Framework

For building REST APIs, use Django REST Framework (DRF):

```bash
pip install djangorestframework
```

### Serializers
```python
from rest_framework import serializers
from .models import User, Post

class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'name', 'email', 'created_at']

class PostSerializer(serializers.ModelSerializer):
    author = UserSerializer(read_only=True)
    
    class Meta:
        model = Post
        fields = ['id', 'title', 'content', 'author', 'created_at']
```

### ViewSets
```python
from rest_framework import viewsets, status
from rest_framework.decorators import action
from rest_framework.response import Response
from .models import User, Post
from .serializers import UserSerializer, PostSerializer

class UserViewSet(viewsets.ModelViewSet):
    queryset = User.objects.all()
    serializer_class = UserSerializer
    
    @action(detail=True, methods=['get'])
    def posts(self, request, pk=None):
        user = self.get_object()
        posts = Post.objects.filter(author=user)
        serializer = PostSerializer(posts, many=True)
        return Response(serializer.data)

class PostViewSet(viewsets.ModelViewSet):
    queryset = Post.objects.all()
    serializer_class = PostSerializer
    filterset_fields = ['author', 'created_at']
```

### URL Routing for APIs
```python
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from . import views

router = DefaultRouter()
router.register(r'users', views.UserViewSet)
router.register(r'posts', views.PostViewSet)

urlpatterns = [
    path('', include(router.urls)),
]
```

## Migrations

```bash
# Create migration
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Show migration status
python manage.py showmigrations
```

## Admin Interface

```python
# admin.py
from django.contrib import admin
from .models import User, Post

@admin.register(User)
class UserAdmin(admin.ModelAdmin):
    list_display = ['name', 'email', 'created_at']
    search_fields = ['name', 'email']
    list_filter = ['created_at']

@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ['title', 'author', 'created_at']
    search_fields = ['title', 'content']
    list_filter = ['created_at', 'author']
```

Access at: `http://localhost:8000/admin/`

## Testing

```python
# tests.py
from django.test import TestCase
from .models import User, Post

class UserModelTest(TestCase):
    def setUp(self):
        self.user = User.objects.create(
            name='John Doe',
            email='john@example.com'
        )
    
    def test_user_creation(self):
        self.assertEqual(self.user.name, 'John Doe')
        self.assertEqual(User.objects.count(), 1)

class UserAPITest(TestCase):
    def setUp(self):
        self.user = User.objects.create(
            name='Jane Doe',
            email='jane@example.com'
        )
    
    def test_get_users(self):
        response = self.client.get('/api/users/')
        self.assertEqual(response.status_code, 200)
```

Run tests:
```bash
python manage.py test
```

## Best Practices

1. **Use Migrations**: Always use migrations for schema changes
2. **Environment Variables**: Use django-environ for configuration
3. **Logging**: Configure proper logging
4. **Security**: Keep DEBUG=False in production
5. **Database Optimization**: Use select_related and prefetch_related
6. **Caching**: Implement caching for performance
7. **Testing**: Write comprehensive tests
8. **Code Organization**: Keep apps focused and reusable
9. **Virtual Environments**: Always use virtual environments
10. **Settings**: Use separate settings for development/production

## Deployment

- **Heroku**: `Procfile` and `requirements.txt`
- **AWS**: Elastic Beanstalk or EC2
- **Google Cloud**: App Engine or Cloud Run
- **PythonAnywhere**: Simple Django hosting
- **DigitalOcean**: Droplets with Gunicorn/Nginx
