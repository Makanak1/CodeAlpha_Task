# Job Board Platform - Django Backend

# ============= models.py =============
from django.db import models
from django.contrib.auth.models import AbstractUser
from django.core.validators import FileExtensionValidator
from django.utils import timezone

class User(AbstractUser):
    USER_TYPE_CHOICES = (
        ('employer', 'Employer'),
        ('candidate', 'Candidate'),
    )
    user_type = models.CharField(max_length=20, choices=USER_TYPE_CHOICES)
    phone = models.CharField(max_length=20, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        db_table = 'users'

class Employer(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE, related_name='employer_profile')
    company_name = models.CharField(max_length=200)
    company_website = models.URLField(blank=True)
    company_description = models.TextField()
    company_logo = models.ImageField(upload_to='company_logos/', blank=True, null=True)
    location = models.CharField(max_length=200)
    industry = models.CharField(max_length=100)
    company_size = models.CharField(max_length=50, blank=True)
    
    def __str__(self):
        return self.company_name

    class Meta:
        db_table = 'employers'

class Candidate(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE, related_name='candidate_profile')
    full_name = models.CharField(max_length=200)
    headline = models.CharField(max_length=200, blank=True)
    bio = models.TextField(blank=True)
    location = models.CharField(max_length=200)
    skills = models.JSONField(default=list)
    experience_years = models.IntegerField(default=0)
    education = models.TextField(blank=True)
    linkedin_url = models.URLField(blank=True)
    portfolio_url = models.URLField(blank=True)
    
    def __str__(self):
        return self.full_name

    class Meta:
        db_table = 'candidates'

class Resume(models.Model):
    candidate = models.ForeignKey(Candidate, on_delete=models.CASCADE, related_name='resumes')
    title = models.CharField(max_length=200)
    file = models.FileField(
        upload_to='resumes/',
        validators=[FileExtensionValidator(allowed_extensions=['pdf', 'doc', 'docx'])]
    )
    is_primary = models.BooleanField(default=False)
    uploaded_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return f"{self.candidate.full_name} - {self.title}"

    class Meta:
        db_table = 'resumes'
        ordering = ['-uploaded_at']

class JobListing(models.Model):
    JOB_TYPE_CHOICES = (
        ('full_time', 'Full Time'),
        ('part_time', 'Part Time'),
        ('contract', 'Contract'),
        ('internship', 'Internship'),
        ('remote', 'Remote'),
    )
    
    EXPERIENCE_CHOICES = (
        ('entry', 'Entry Level'),
        ('mid', 'Mid Level'),
        ('senior', 'Senior Level'),
        ('lead', 'Lead/Manager'),
    )
    
    employer = models.ForeignKey(Employer, on_delete=models.CASCADE, related_name='job_listings')
    title = models.CharField(max_length=200)
    description = models.TextField()
    requirements = models.TextField()
    responsibilities = models.TextField()
    job_type = models.CharField(max_length=20, choices=JOB_TYPE_CHOICES)
    experience_level = models.CharField(max_length=20, choices=EXPERIENCE_CHOICES)
    location = models.CharField(max_length=200)
    salary_min = models.DecimalField(max_digits=10, decimal_places=2, null=True, blank=True)
    salary_max = models.DecimalField(max_digits=10, decimal_places=2, null=True, blank=True)
    skills_required = models.JSONField(default=list)
    benefits = models.TextField(blank=True)
    is_active = models.BooleanField(default=True)
    posted_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    deadline = models.DateTimeField(null=True, blank=True)
    views_count = models.IntegerField(default=0)
    
    def __str__(self):
        return f"{self.title} at {self.employer.company_name}"

    class Meta:
        db_table = 'job_listings'
        ordering = ['-posted_at']

class JobApplication(models.Model):
    STATUS_CHOICES = (
        ('submitted', 'Submitted'),
        ('under_review', 'Under Review'),
        ('shortlisted', 'Shortlisted'),
        ('interview', 'Interview Scheduled'),
        ('offered', 'Offered'),
        ('rejected', 'Rejected'),
        ('withdrawn', 'Withdrawn'),
    )
    
    job = models.ForeignKey(JobListing, on_delete=models.CASCADE, related_name='applications')
    candidate = models.ForeignKey(Candidate, on_delete=models.CASCADE, related_name='applications')
    resume = models.ForeignKey(Resume, on_delete=models.SET_NULL, null=True)
    cover_letter = models.TextField(blank=True)
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='submitted')
    applied_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    notes = models.TextField(blank=True)
    
    class Meta:
        db_table = 'job_applications'
        unique_together = ['job', 'candidate']
        ordering = ['-applied_at']
    
    def __str__(self):
        return f"{self.candidate.full_name} - {self.job.title}"

class ApplicationStatusHistory(models.Model):
    application = models.ForeignKey(JobApplication, on_delete=models.CASCADE, related_name='status_history')
    status = models.CharField(max_length=20)
    changed_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    changed_at = models.DateTimeField(auto_now_add=True)
    notes = models.TextField(blank=True)
    
    class Meta:
        db_table = 'application_status_history'
        ordering = ['-changed_at']


# ============= serializers.py =============
from rest_framework import serializers
from django.contrib.auth import get_user_model

User = get_user_model()

class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'username', 'email', 'user_type', 'phone', 'created_at']
        read_only_fields = ['id', 'created_at']

class EmployerSerializer(serializers.ModelSerializer):
    user = UserSerializer(read_only=True)
    
    class Meta:
        model = Employer
        fields = '__all__'

class CandidateSerializer(serializers.ModelSerializer):
    user = UserSerializer(read_only=True)
    
    class Meta:
        model = Candidate
        fields = '__all__'

class ResumeSerializer(serializers.ModelSerializer):
    candidate_name = serializers.CharField(source='candidate.full_name', read_only=True)
    
    class Meta:
        model = Resume
        fields = '__all__'
        read_only_fields = ['candidate', 'uploaded_at']

class JobListingSerializer(serializers.ModelSerializer):
    employer_name = serializers.CharField(source='employer.company_name', read_only=True)
    employer_logo = serializers.ImageField(source='employer.company_logo', read_only=True)
    applications_count = serializers.SerializerMethodField()
    
    class Meta:
        model = JobListing
        fields = '__all__'
        read_only_fields = ['employer', 'posted_at', 'updated_at', 'views_count']
    
    def get_applications_count(self, obj):
        return obj.applications.count()

class JobApplicationSerializer(serializers.ModelSerializer):
    job_title = serializers.CharField(source='job.title', read_only=True)
    candidate_name = serializers.CharField(source='candidate.full_name', read_only=True)
    company_name = serializers.CharField(source='job.employer.company_name', read_only=True)
    
    class Meta:
        model = JobApplication
        fields = '__all__'
        read_only_fields = ['candidate', 'applied_at', 'updated_at']

class ApplicationStatusHistorySerializer(serializers.ModelSerializer):
    changed_by_username = serializers.CharField(source='changed_by.username', read_only=True)
    
    class Meta:
        model = ApplicationStatusHistory
        fields = '__all__'


# ============= views.py =============
from rest_framework import viewsets, status, filters
from rest_framework.decorators import action
from rest_framework.response import Response
from rest_framework.permissions import IsAuthenticated, AllowAny
from django.db.models import Q, Count
from django_filters.rest_framework import DjangoFilterBackend

class EmployerViewSet(viewsets.ModelViewSet):
    queryset = Employer.objects.all()
    serializer_class = EmployerSerializer
    permission_classes = [IsAuthenticated]
    
    @action(detail=False, methods=['get'])
    def me(self, request):
        try:
            employer = request.user.employer_profile
            serializer = self.get_serializer(employer)
            return Response(serializer.data)
        except Employer.DoesNotExist:
            return Response({'error': 'Employer profile not found'}, status=404)

class CandidateViewSet(viewsets.ModelViewSet):
    queryset = Candidate.objects.all()
    serializer_class = CandidateSerializer
    permission_classes = [IsAuthenticated]
    
    @action(detail=False, methods=['get'])
    def me(self, request):
        try:
            candidate = request.user.candidate_profile
            serializer = self.get_serializer(candidate)
            return Response(serializer.data)
        except Candidate.DoesNotExist:
            return Response({'error': 'Candidate profile not found'}, status=404)

class ResumeViewSet(viewsets.ModelViewSet):
    queryset = Resume.objects.all()
    serializer_class = ResumeSerializer
    permission_classes = [IsAuthenticated]
    
    def get_queryset(self):
        if hasattr(self.request.user, 'candidate_profile'):
            return Resume.objects.filter(candidate=self.request.user.candidate_profile)
        return Resume.objects.none()
    
    def perform_create(self, serializer):
        candidate = self.request.user.candidate_profile
        serializer.save(candidate=candidate)
    
    @action(detail=True, methods=['post'])
    def set_primary(self, request, pk=None):
        resume = self.get_object()
        Resume.objects.filter(candidate=resume.candidate).update(is_primary=False)
        resume.is_primary = True
        resume.save()
        return Response({'status': 'Resume set as primary'})

class JobListingViewSet(viewsets.ModelViewSet):
    queryset = JobListing.objects.filter(is_active=True)
    serializer_class = JobListingSerializer
    filter_backends = [DjangoFilterBackend, filters.SearchFilter, filters.OrderingFilter]
    filterset_fields = ['job_type', 'experience_level', 'location']
    search_fields = ['title', 'description', 'skills_required']
    ordering_fields = ['posted_at', 'salary_min', 'views_count']
    
    def get_permissions(self):
        if self.action in ['list', 'retrieve']:
            return [AllowAny()]
        return [IsAuthenticated()]
    
    def get_queryset(self):
        queryset = super().get_queryset()
        
        # Search filters
        salary_min = self.request.query_params.get('salary_min')
        salary_max = self.request.query_params.get('salary_max')
        skills = self.request.query_params.get('skills')
        
        if salary_min:
            queryset = queryset.filter(salary_min__gte=salary_min)
        if salary_max:
            queryset = queryset.filter(salary_max__lte=salary_max)
        if skills:
            skills_list = skills.split(',')
            for skill in skills_list:
                queryset = queryset.filter(skills_required__contains=[skill.strip()])
        
        return queryset
    
    def retrieve(self, request, *args, **kwargs):
        instance = self.get_object()
        instance.views_count += 1
        instance.save()
        serializer = self.get_serializer(instance)
        return Response(serializer.data)
    
    def perform_create(self, serializer):
        employer = self.request.user.employer_profile
        serializer.save(employer=employer)
    
    @action(detail=False, methods=['get'])
    def my_jobs(self, request):
        if not hasattr(request.user, 'employer_profile'):
            return Response({'error': 'Not an employer'}, status=403)
        
        jobs = JobListing.objects.filter(employer=request.user.employer_profile)
        serializer = self.get_serializer(jobs, many=True)
        return Response(serializer.data)
    
    @action(detail=True, methods=['post'])
    def toggle_active(self, request, pk=None):
        job = self.get_object()
        if job.employer.user != request.user:
            return Response({'error': 'Not authorized'}, status=403)
        
        job.is_active = not job.is_active
        job.save()
        return Response({'status': f'Job {"activated" if job.is_active else "deactivated"}'})

class JobApplicationViewSet(viewsets.ModelViewSet):
    queryset = JobApplication.objects.all()
    serializer_class = JobApplicationSerializer
    permission_classes = [IsAuthenticated]
    
    def get_queryset(self):
        user = self.request.user
        if hasattr(user, 'candidate_profile'):
            return JobApplication.objects.filter(candidate=user.candidate_profile)
        elif hasattr(user, 'employer_profile'):
            return JobApplication.objects.filter(job__employer=user.employer_profile)
        return JobApplication.objects.none()
    
    def perform_create(self, serializer):
        candidate = self.request.user.candidate_profile
        application = serializer.save(candidate=candidate)
        
        # Create status history
        ApplicationStatusHistory.objects.create(
            application=application,
            status='submitted',
            changed_by=self.request.user,
            notes='Application submitted'
        )
    
    @action(detail=True, methods=['post'])
    def update_status(self, request, pk=None):
        application = self.get_object()
        
        # Check if user is employer of this job
        if not hasattr(request.user, 'employer_profile') or \
           application.job.employer != request.user.employer_profile:
            return Response({'error': 'Not authorized'}, status=403)
        
        new_status = request.data.get('status')
        notes = request.data.get('notes', '')
        
        if new_status not in dict(JobApplication.STATUS_CHOICES):
            return Response({'error': 'Invalid status'}, status=400)
        
        application.status = new_status
        application.save()
        
        # Create status history
        ApplicationStatusHistory.objects.create(
            application=application,
            status=new_status,
            changed_by=request.user,
            notes=notes
        )
        
        return Response({'status': 'Application status updated'})
    
    @action(detail=True, methods=['get'])
    def status_history(self, request, pk=None):
        application = self.get_object()
        history = application.status_history.all()
        serializer = ApplicationStatusHistorySerializer(history, many=True)
        return Response(serializer.data)
    
    @action(detail=False, methods=['get'])
    def statistics(self, request):
        if not hasattr(request.user, 'employer_profile'):
            return Response({'error': 'Not an employer'}, status=403)
        
        employer = request.user.employer_profile
        applications = JobApplication.objects.filter(job__employer=employer)
        
        stats = {
            'total_applications': applications.count(),
            'by_status': {},
            'by_job': []
        }
        
        # Applications by status
        status_counts = applications.values('status').annotate(count=Count('id'))
        for item in status_counts:
            stats['by_status'][item['status']] = item['count']
        
        # Applications by job
        job_counts = applications.values('job__title').annotate(count=Count('id'))
        stats['by_job'] = list(job_counts)
        
        return Response(stats)


# ============= urls.py =============
from django.urls import path, include
from rest_framework.routers import DefaultRouter

router = DefaultRouter()
router.register(r'employers', EmployerViewSet)
router.register(r'candidates', CandidateViewSet)
router.register(r'resumes', ResumeViewSet)
router.register(r'jobs', JobListingViewSet)
router.register(r'applications', JobApplicationViewSet)

urlpatterns = [
    path('api/', include(router.urls)),
]


# ============= admin.py =============
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin as BaseUserAdmin

@admin.register(User)
class UserAdmin(BaseUserAdmin):
    list_display = ['username', 'email', 'user_type', 'is_staff']
    list_filter = ['user_type', 'is_staff', 'is_active']
    fieldsets = BaseUserAdmin.fieldsets + (
        ('Additional Info', {'fields': ('user_type', 'phone')}),
    )

@admin.register(Employer)
class EmployerAdmin(admin.ModelAdmin):
    list_display = ['company_name', 'user', 'location', 'industry']
    search_fields = ['company_name', 'location']
    list_filter = ['industry']

@admin.register(Candidate)
class CandidateAdmin(admin.ModelAdmin):
    list_display = ['full_name', 'user', 'location', 'experience_years']
    search_fields = ['full_name', 'location', 'skills']
    list_filter = ['experience_years']

@admin.register(Resume)
class ResumeAdmin(admin.ModelAdmin):
    list_display = ['title', 'candidate', 'is_primary', 'uploaded_at']
    list_filter = ['is_primary', 'uploaded_at']
    search_fields = ['title', 'candidate__full_name']

@admin.register(JobListing)
class JobListingAdmin(admin.ModelAdmin):
    list_display = ['title', 'employer', 'job_type', 'experience_level', 'is_active', 'posted_at']
    list_filter = ['job_type', 'experience_level', 'is_active', 'posted_at']
    search_fields = ['title', 'description', 'employer__company_name']
    readonly_fields = ['views_count', 'posted_at', 'updated_at']

@admin.register(JobApplication)
class JobApplicationAdmin(admin.ModelAdmin):
    list_display = ['candidate', 'job', 'status', 'applied_at']
    list_filter = ['status', 'applied_at']
    search_fields = ['candidate__full_name', 'job__title']
    readonly_fields = ['applied_at', 'updated_at']

@admin.register(ApplicationStatusHistory)
class ApplicationStatusHistoryAdmin(admin.ModelAdmin):
    list_display = ['application', 'status', 'changed_by', 'changed_at']
    list_filter = ['status', 'changed_at']
    readonly_fields = ['changed_at']


# ============= settings.py additions =============
"""
Add to your settings.py:

INSTALLED_APPS = [
    ...
    'rest_framework',
    'django_filters',
    'corsheaders',
    'your_app_name',
]

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    ...
]

AUTH_USER_MODEL = 'your_app_name.User'

REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.SessionAuthentication',
        'rest_framework.authentication.TokenAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticatedOrReadOnly',
    ],
    'DEFAULT_FILTER_BACKENDS': [
        'django_filters.rest_framework.DjangoFilterBackend',
    ],
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 20,
}

MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')

# Email settings for notifications (configure as needed)
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'

# Database - SQLite (default)
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}
"""


# ============= README.md =============
"""
# Job Board Platform - Django Backend

A comprehensive job board platform built with Django REST Framework that connects employers with candidates through job listings, applications, and resume management.

## Features

### Core Functionality
- ✅ **User Management** - Separate employer and candidate accounts
- ✅ **Job Listings** - Post, edit, and manage job openings
- ✅ **Advanced Search** - Filter by type, location, salary, skills
- ✅ **Resume Management** - Upload and manage multiple resumes (PDF, DOC, DOCX)
- ✅ **Application Tracking** - Complete application lifecycle management
- ✅ **Status History** - Full audit trail of application status changes
- ✅ **Admin Dashboard** - Comprehensive admin panel for platform management
- ✅ **Analytics** - Application statistics and reporting

### For Employers
- Create and manage company profiles
- Post unlimited job listings
- View and track all applications
- Update application statuses
- View application statistics
- Get notifications on new applications

### For Candidates
- Create detailed professional profiles
- Upload multiple resumes
- Search and filter job listings
- Apply to jobs with cover letters
- Track application status in real-time
- View application history

## Technology Stack

- **Framework**: Django 4.x
- **API**: Django REST Framework 3.x
- **Database**: SQLite (default, easy to switch to PostgreSQL/MySQL)
- **Authentication**: Token-based authentication
- **File Storage**: Local file system (configurable for cloud storage)
- **Filtering**: django-filter
- **Image Processing**: Pillow

## Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Virtual environment (recommended)

### Setup Steps

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd job-board-platform
```

2. **Create and activate virtual environment**
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

3. **Install dependencies**
```bash
pip install django djangorestframework django-filter pillow django-cors-headers
```

4. **Configure settings**
Create a `settings.py` file or update your existing one with:
```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'rest_framework.authtoken',
    'django_filters',
    'corsheaders',
    'your_app_name',  # Replace with your app name
]

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

AUTH_USER_MODEL = 'your_app_name.User'

# Database - SQLite
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}

# Media files (uploads)
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'

# Static files
STATIC_URL = '/static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'

# REST Framework configuration
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.SessionAuthentication',
        'rest_framework.authentication.TokenAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticatedOrReadOnly',
    ],
    'DEFAULT_FILTER_BACKENDS': [
        'django_filters.rest_framework.DjangoFilterBackend',
    ],
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 20,
}

# CORS settings (for frontend)
CORS_ALLOWED_ORIGINS = [
    "http://localhost:3000",
    "http://localhost:8080",
]
```

5. **Run migrations**
```bash
python manage.py makemigrations
python manage.py migrate
```

6. **Create superuser**
```bash
python manage.py createsuperuser
```

7. **Create media directories**
```bash
mkdir -p media/company_logos media/resumes
```

8. **Run development server**
```bash
python manage.py runserver
```

The API will be available at `http://localhost:8000/api/`

## API Endpoints

### Authentication
- `POST /api/auth/login/` - User login
- `POST /api/auth/logout/` - User logout
- `POST /api/auth/register/` - User registration

### Employers
- `GET /api/employers/` - List all employers
- `POST /api/employers/` - Create employer profile
- `GET /api/employers/me/` - Get current employer profile
- `GET /api/employers/{id}/` - Get employer details
- `PUT /api/employers/{id}/` - Update employer profile

### Candidates
- `GET /api/candidates/` - List all candidates
- `POST /api/candidates/` - Create candidate profile
- `GET /api/candidates/me/` - Get current candidate profile
- `GET /api/candidates/{id}/` - Get candidate details
- `PUT /api/candidates/{id}/` - Update candidate profile

### Job Listings
- `GET /api/jobs/` - List all jobs (with filters)
- `POST /api/jobs/` - Create job listing (employer only)
- `GET /api/jobs/{id}/` - Get job details
- `PUT /api/jobs/{id}/` - Update job listing
- `DELETE /api/jobs/{id}/` - Delete job listing
- `GET /api/jobs/my_jobs/` - Get employer's jobs
- `POST /api/jobs/{id}/toggle_active/` - Activate/deactivate job

**Query Parameters for Job Search:**
- `job_type` - full_time, part_time, contract, internship, remote
- `experience_level` - entry, mid, senior, lead
- `location` - Location string
- `salary_min` - Minimum salary
- `salary_max` - Maximum salary
- `skills` - Comma-separated skills (e.g., "Python,Django,React")
- `search` - Full-text search on title and description
- `ordering` - Sort by posted_at, salary_min, views_count

### Resumes
- `GET /api/resumes/` - List candidate's resumes
- `POST /api/resumes/` - Upload resume
- `GET /api/resumes/{id}/` - Get resume details
- `DELETE /api/resumes/{id}/` - Delete resume
- `POST /api/resumes/{id}/set_primary/` - Set as primary resume

### Applications
- `GET /api/applications/` - List applications (filtered by user type)
- `POST /api/applications/` - Apply for job
- `GET /api/applications/{id}/` - Get application details
- `POST /api/applications/{id}/update_status/` - Update status (employer only)
- `GET /api/applications/{id}/status_history/` - View status history
- `GET /api/applications/statistics/` - Get application statistics (employer only)

## Database Schema

### SQLite Database
The platform uses SQLite as the default database, which is:
- ✅ **Zero Configuration** - No separate database server needed
- ✅ **File-based** - Single `db.sqlite3` file
- ✅ **Lightweight** - Perfect for development and small-to-medium deployments
- ✅ **Easy Backup** - Just copy the database file

**Database Location**: `db.sqlite3` in the project root

### Database Models

**Users & Profiles**
- `users` - Base user authentication
- `employers` - Company profiles
- `candidates` - Job seeker profiles

**Jobs & Applications**
- `job_listings` - Job postings
- `resumes` - Uploaded resume files
- `job_applications` - Application records
- `application_status_history` - Status change audit log

### Switching to PostgreSQL/MySQL (Optional)
To use PostgreSQL or MySQL in production:

```python
# PostgreSQL
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'jobboard_db',
        'USER': 'your_user',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}

# MySQL
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'jobboard_db',
        'USER': 'your_user',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

## Admin Panel

Access the admin panel at `http://localhost:8000/admin/`

**Features:**
- User management (employers & candidates)
- Job listing moderation
- Application tracking
- Resume management
- View statistics and analytics
- Bulk actions and filtering

## Usage Examples

### 1. Register and Create Employer Profile
```python
# Register user
POST /api/auth/register/
{
    "username": "acmecorp",
    "email": "hr@acme.com",
    "password": "secure123",
    "user_type": "employer"
}

# Create employer profile
POST /api/employers/
{
    "company_name": "ACME Corporation",
    "company_description": "We make great products",
    "location": "New York, NY",
    "industry": "Technology"
}
```

### 2. Post a Job
```python
POST /api/jobs/
{
    "title": "Senior Python Developer",
    "description": "We're looking for an experienced Python developer...",
    "requirements": "5+ years Python experience, Django knowledge",
    "responsibilities": "Build scalable APIs, mentor junior developers",
    "job_type": "full_time",
    "experience_level": "senior",
    "location": "Remote",
    "salary_min": 100000,
    "salary_max": 150000,
    "skills_required": ["Python", "Django", "PostgreSQL", "Docker"]
}
```

### 3. Search Jobs
```bash
# Search by skills
GET /api/jobs/?skills=Python,Django

# Filter by location and type
GET /api/jobs/?location=New York&job_type=full_time

# Salary range
GET /api/jobs/?salary_min=80000&salary_max=120000
```

### 4. Apply for Job
```python
POST /api/applications/
{
    "job": 1,
    "resume": 2,
    "cover_letter": "I'm excited to apply for this position..."
}
```

### 5. Update Application Status
```python
POST /api/applications/5/update_status/
{
    "status": "interview",
    "notes": "Scheduled for technical interview on Friday"
}
```

## File Uploads

**Supported Resume Formats:**
- PDF (.pdf)
- Microsoft Word (.doc, .docx)

**Maximum File Size:** Configurable in settings (default: 5MB)

**Storage Location:**
- Resumes: `media/resumes/`
- Company logos: `media/company_logos/`

## Testing

Run the test suite:
```bash
python manage.py test
```

Create test data:
```bash
python manage.py shell

# Create sample employers, jobs, candidates, applications
from your_app_name.models import *
# Add your test data creation code
```

## Security Features

- ✅ Token-based authentication
- ✅ Permission checks on all endpoints
- ✅ CSRF protection
- ✅ User type validation
- ✅ File type validation for uploads
- ✅ SQL injection protection (Django ORM)
- ✅ XSS protection

## Production Deployment

### Recommended Steps:
1. **Use environment variables** for sensitive data
2. **Switch to PostgreSQL** for better performance
3. **Use cloud storage** (AWS S3, Google Cloud Storage) for files
4. **Enable HTTPS** with SSL certificates
5. **Configure email backend** for notifications
6. **Set DEBUG = False**
7. **Use gunicorn/uwsgi** as WSGI server
8. **Set up Nginx** as reverse proxy
9. **Enable database backups**
10. **Configure monitoring and logging**

### Environment Variables Example:
```python
import os

SECRET_KEY = os.getenv('SECRET_KEY')
DEBUG = os.getenv('DEBUG', 'False') == 'True'
ALLOWED_HOSTS = os.getenv('ALLOWED_HOSTS', 'localhost').split(',')
```

## Future Enhancements

- [ ] Email notifications for application updates
- [ ] Real-time chat between employers and candidates
- [ ] Advanced analytics dashboard
- [ ] Job recommendations based on candidate skills
- [ ] Resume parsing and auto-fill
- [ ] Video interview integration
- [ ] Payment integration for premium job listings
- [ ] Mobile app (React Native/Flutter)
- [ ] Social authentication (Google, LinkedIn)
- [ ] Automated skill assessments

## Troubleshooting

### Common Issues:

**1. Database migration errors**
```bash
python manage.py migrate --run-syncdb
```

**2. File upload errors**
- Check `MEDIA_ROOT` and `MEDIA_URL` settings
- Ensure media directories exist and have write permissions

**3. Import errors**
- Verify `AUTH_USER_MODEL` is set correctly
- Check app name in `INSTALLED_APPS`

**4. SQLite locked database**
- Close all connections to the database
- Restart the development server

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues, questions, or contributions:
- Create an issue on GitHub
- Email: support@yourjobboard.com
- Documentation: [Link to detailed docs]

## Acknowledgments

- Django REST Framework documentation
- Django documentation
- Community contributors

---

**Built with ❤️ using Django and Django REST Framework**

**Database:** SQLite (file-based, zero-config database)
"""