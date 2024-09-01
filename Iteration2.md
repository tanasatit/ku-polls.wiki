## Iteration 2 Plan

### Goal
Enhance the user experience and improve configuration management in the polls app.

### Milestones
1. **Enhanced Navigation:**
   - Redirect the base URL to the polls index page.
   - Ensure navigation links and buttons are consistent and user-friendly.

2. **UI Improvements:**
   - Style buttons consistently across all pages.
   - Add background images to specific pages, such as the results page.

3. **Configuration Management:**
   - Externalize configuration data using `python-decouple` to manage sensitive settings and other configurations.

### Features and Implementation

#### 1. Enhanced Navigation

**Update `urls.py` to include a base URL redirection:**

```python
from django.urls import path
from django.views.generic.base import RedirectView
from . import views

app_name = 'polls'

urlpatterns = [
    path('', RedirectView.as_view(url='/polls/', permanent=True), name='redirect_to_index'),
    path('polls/', views.IndexView.as_view(), name='index'),
    path('polls/<int:pk>/', views.DetailView.as_view(), name='detail'),
    path('polls/<int:pk>/results/', views.ResultsView.as_view(), name='results'),
    path('polls/<int:question_id>/vote/', views.vote, name='vote'),
]
