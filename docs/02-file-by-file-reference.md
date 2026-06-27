# File-by-File Reference

Every source file in the project is documented below. Each entry covers: **objective**, **how it works technically**, **code walkthrough**, and **relationships to other files**.

---

## Project Root

---

### `manage.py`

**Objective:** Provide a command-line interface for running Django management commands such as `runserver`, `migrate`, `makemigrations`, `createsuperuser`, and `shell`.

**How it works:** Sets the `DJANGO_SETTINGS_MODULE` environment variable to `puddle.settings` and calls `django.core.management.execute_from_command_line()`. Django reads this env variable to locate all project configuration.

**Code walkthrough:**
```python
os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'puddle.settings')
```
This line is the only meaningful content — it tells Django where settings live before delegating to the framework's CLI machinery.

**Relations:** Depends on `puddle/settings.py`. Used by every developer to run the project locally. Never imported by application code.

---

## `puddle/` — Project Configuration

---

### `puddle/settings.py`

**Objective:** Central configuration for the entire Django project. Controls which apps are active, which middleware runs, database connection, static/media file paths, authentication redirects, and security settings.

**How it works:** Django reads this module at startup and uses its variables to configure every subsystem. Settings are plain Python variables — no special syntax.

**Key sections and their purpose:**

| Setting | Value | Purpose |
|---|---|---|
| `SECRET_KEY` | long random string | Signs cookies and CSRF tokens. Must be kept secret in production. |
| `DEBUG = True` | boolean | Shows detailed error pages. Must be `False` in production. |
| `INSTALLED_APPS` | list of strings | Registers active apps. Django scans these for models, templates, static files. |
| `MIDDLEWARE` | ordered list | Request/response processing pipeline. Order matters. |
| `DATABASES` | dict | SQLite file at `BASE_DIR/db.sqlite3`. |
| `STATIC_URL` | `'static/'` | URL prefix for static files. |
| `MEDIA_URL` / `MEDIA_ROOT` | `'media/'` / `BASE_DIR/media` | Where uploaded files are served from and stored on disk. |
| `LOGIN_URL` | `'/login/'` | Where `@login_required` redirects unauthenticated users. |
| `LOGIN_REDIRECT_URL` | `'/'` | Where users land after a successful login. |
| `LOGOUT_REDIRECT_URL` | `'/'` | Where users land after logging out. |

**INSTALLED_APPS — what each entry does:**
- `django.contrib.admin` — the `/admin/` interface
- `django.contrib.auth` — User model, login/logout, password hashing
- `django.contrib.contenttypes` — generic relations framework (required by auth)
- `django.contrib.sessions` — server-side session storage
- `django.contrib.messages` — one-time flash messages
- `django.contrib.staticfiles` — static file discovery and serving
- `conversation`, `core`, `dashboard`, `item` — the four project apps

**MIDDLEWARE pipeline (in order):**
1. `SecurityMiddleware` — sets security headers
2. `SessionMiddleware` — attaches session to every request
3. `CommonMiddleware` — URL normalisation
4. `CsrfViewMiddleware` — CSRF token validation on POST
5. `AuthenticationMiddleware` — attaches `request.user` from session
6. `MessageMiddleware` — enables flash messages
7. `XFrameOptionsMiddleware` — prevents clickjacking via `X-Frame-Options` header

**Relations:** Every other file in the project depends on this file implicitly through Django's startup process. `manage.py` and `wsgi.py` point to it by name.

---

### `puddle/urls.py`

**Objective:** Root URL dispatcher — maps incoming URL paths to the correct app's URL module.

**How it works:** Uses `include()` to delegate URL matching to each app's own `urls.py`. Also serves user-uploaded media files in development mode via `static()`.

**Code walkthrough:**
```python
urlpatterns = [
    path('', include('core.urls')),           # / and /login/ /signup/ etc.
    path('items/', include('item.urls')),      # /items/ and /items/<pk>/ etc.
    path('dashboard/', include('dashboard.urls')), # /dashboard/
    path('inbox/', include('conversation.urls')),  # /inbox/ etc.
    path('admin/', admin.site.urls),           # /admin/
] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

The `+ static(...)` appends a URL pattern that serves files from `media/` at the `/media/` URL. This only works when `DEBUG=True`.

**Relations:** Includes `core/urls.py`, `item/urls.py`, `dashboard/urls.py`, `conversation/urls.py`. Every URL in the site traces back to this file.

---

### `puddle/wsgi.py` and `puddle/asgi.py`

**Objective:** Entrypoints for deploying the application on a web server.

**How it works:** `wsgi.py` exposes a `application` callable for synchronous WSGI servers (Gunicorn, uWSGI). `asgi.py` exposes the same for async ASGI servers (Uvicorn, Daphne). In development, `manage.py runserver` uses the WSGI interface internally.

**Relations:** Both point to `puddle.settings`. Neither is used during local development.

---

## `core/` App

---

### `core/models.py`

**Objective:** Placeholder — `core` has no domain models of its own.

**How it works:** The file exists because Django expects every app to have a `models.py`. The `core` app relies entirely on Django's built-in `User` model from `django.contrib.auth`.

**Relations:** `core/forms.py` imports `User` directly from `django.contrib.auth.models`.

---

### `core/forms.py`

**Objective:** Define the login and signup forms with custom styling and validation.

**How it works:** Extends Django's built-in `AuthenticationForm` and `UserCreationForm`, overriding only the widget attributes to add placeholder text. All validation logic (password matching, username uniqueness, minimum password length) is inherited from the parent classes.

**Code walkthrough:**
```python
class LoginForm(AuthenticationForm):
    username = forms.CharField(widget=forms.TextInput(attrs={'placeholder': 'Your username', ...}))
    password = forms.CharField(widget=forms.PasswordInput(attrs={'placeholder': 'Your password', ...}))
```
`AuthenticationForm` already validates credentials against the database. This subclass only modifies the rendered HTML.

```python
class SignupForm(UserCreationForm):
    class Meta:
        model = User
        fields = ('username', 'email', 'password1', 'password2')
```
`UserCreationForm` handles password hashing and saving the new user. The `Meta.fields` list controls which fields appear.

**Relations:** `LoginForm` is used in `core/urls.py` (passed to Django's built-in `LoginView`). `SignupForm` is used in `core/views.py`. Both are rendered in `core/templates/core/login.html` and `signup.html`.

---

### `core/views.py`

**Objective:** Handle requests for the homepage, contact page, and signup flow.

**How it works:** Three simple view functions. `index` queries the six newest items and all categories to populate the homepage. `signup` processes the `SignupForm` — on valid POST it saves the user and redirects to login; on GET it renders a blank form. Both form views are decorated with `@never_cache` to prevent browsers from caching and re-displaying submitted form data when the user presses back.

**Code walkthrough:**
```python
def index(request):
    items = Item.objects.filter(is_sold=False)[0:6]  # newest 6 unsold items
    categories = Category.objects.all()
    return render(request, 'core/index.html', {...})

@never_cache
def signup(request):
    if request.method == 'POST':
        form = SignupForm(request.POST)
        if form.is_valid():
            form.save()          # creates User in database
            return redirect('/login/')
    else:
        form = SignupForm()      # blank form on GET
    return render(request, 'core/signup.html', {'form': form})
```

**Relations:** Imports `Item` and `Category` from `item/models.py`. Uses `SignupForm` from `core/forms.py`. Renders templates in `core/templates/core/`. The login/logout views are not here — they are Django's built-in `LoginView` and `LogoutView` wired directly in `core/urls.py`.

---

### `core/urls.py`

**Objective:** Define URL patterns for the core app and wire up Django's built-in auth views for login and logout.

**How it works:** Uses `app_name = 'core'` for URL namespacing. Passes `LoginForm` and a custom template to `LoginView`. Wraps `LoginView` in `never_cache` so back-navigation after login doesn't show a stale cached form. `LogoutView` responds to POST requests only (Django 4.1+ security default).

**Code walkthrough:**
```python
app_name = 'core'

urlpatterns = [
    path('', views.index, name='index'),
    path('contact/', views.contact, name='contact'),
    path('signup/', views.signup, name='signup'),
    path('login/', never_cache(auth_views.LoginView.as_view(
        template_name='core/login.html',
        authentication_form=LoginForm
    )), name='login'),
    path('logout/', auth_views.LogoutView.as_view(), name='logout'),
]
```

**Relations:** Included by `puddle/urls.py` at the root path. Views come from `core/views.py`. Forms come from `core/forms.py`. Templates referenced here live in `core/templates/core/`.

---

### `core/admin.py`

**Objective:** Register core app models with Django's admin interface.

**How it works:** Empty — `core` has no models to register. The file must exist for Django to recognise the app.

---

### `core/templates/core/base.html`

**Objective:** Define the shared HTML layout (shell) that all other templates inherit from. Every page on the site — regardless of which app rendered it — uses this file as its outer wrapper.

**How it works:** Uses Django's template inheritance system. Child templates call `{% extends 'core/base.html' %}` and fill in `{% block content %}` and `{% block title %}`. The base file loads all CSS stylesheets via `{% static %}`, renders the navbar, wraps content in `<main>`, and renders the footer.

**Key parts:**
- `{% load static %}` — enables the `{% static %}` tag to resolve file paths
- Eight `<link>` tags — load all CSS files from `core/static/css/`
- Navbar — logo, nav links, and either auth buttons or the user dropdown menu
- User dropdown — shows username initial as avatar, username, email, and links to Dashboard, Inbox, Sell, and Log out. The Log out button is inside a `<form method="post">` because Django's `LogoutView` requires POST.
- `<main>` — `{% block content %}` goes here
- Footer — logo, about text, links
- Inline `<script>` — toggles the dropdown open/closed; closes it on outside click

**Relations:** Extended by every HTML template in the project. Links to all CSS files in `core/static/css/`. References URLs from all four apps using `{% url 'app:name' %}` tags.

---

### `core/templates/core/index.html`

**Objective:** Render the homepage showing newest listings and category grid.

**How it works:** Extends `base.html`. Renders a hero section with a CTA, a 3-column grid of the 6 newest items (using the `card` CSS component), and a 3-column grid of all categories (using the `category-card` component). Each item card and category links to the appropriate detail/browse URL. Images fall back to `no-image.svg` if the item has no uploaded photo.

**Relations:** Rendered by `core/views.index`. Receives `items` and `categories` in context. Links to `item:detail`, `item:items`, `item:new` URLs.

---

### `core/templates/core/login.html` and `signup.html`

**Objective:** Render authentication forms.

**How it works:** Each extends `base.html` and renders a `.form-card` container. Django form fields (`{{ form.username }}` etc.) are rendered individually so that custom labels and grouping can be applied. Error blocks check `form.errors` and `form.non_field_errors` to display validation messages. Cross-links between login and signup appear at the bottom of each form.

**Relations:** `login.html` receives a `LoginForm` instance from Django's `LoginView`. `signup.html` receives a `SignupForm` from `core/views.signup`. Both POST back to `.` (same URL).

---

### `core/templates/core/contact.html`

**Objective:** Placeholder contact page.

**How it works:** Extends `base.html` and renders a static heading. No form or backend logic.

---

### `core/static/css/base.css`

**Objective:** Foundation layer — CSS reset, design tokens (CSS custom properties), typography scale, utility classes, button variants, and grid helpers used across the entire site.

**How it works:** Declares CSS variables on `:root` (brand colours, surface colour, border colour, spacing radii, shadows). Every other CSS file consumes these variables. Defines `.btn`, `.btn-primary`, `.btn-ghost` etc. as composable button classes. Defines `.grid-3` and `.grid-4` as responsive grid helpers.

**Relations:** Loaded first in `base.html`. All other CSS files depend on the custom properties defined here.

---

### `core/static/css/navbar.css`

**Objective:** Style the top navigation bar and the user account dropdown menu.

**How it works:** `.navbar` is a sticky white bar with a bottom border. `.navbar__inner` is a flex row limited to 1200px. The user dropdown (`.user-menu`) uses `position: relative` on the container and `position: absolute` on the dropdown panel, which is hidden by default (`display: none`) and shown by adding `.is-open` class via JavaScript.

**Relations:** Loaded in `base.html`. Styles elements defined in `base.html`'s navbar markup.

---

### `core/static/css/cards.css`

**Objective:** Style the hero section, item cards, and category cards.

**How it works:** `.card` uses `border` and `box-shadow` for elevation rather than heavy gradients. `.card:hover` lifts slightly with a stronger shadow. `.card__image` uses `aspect-ratio: 4/3` to keep all images the same shape regardless of source dimensions. `.category-card` has a clean border that highlights on hover.

**Relations:** Used on `index.html`, `items.html`, `detail.html` (related items), and `dashboard/index.html`.

---

### `core/static/css/forms.css`

**Objective:** Style all form inputs, labels, form card containers, and error messages consistently across every form in the project.

**How it works:** Targets `input[type="text"]`, `input[type="email"]`, `input[type="password"]`, `textarea`, and `select` globally so that Django's form rendering (via `{{ form.as_p }}` and individual field rendering) picks up styles automatically without needing per-field class attributes. `.form-card` is a centred white card with a shadow used on login, signup, new conversation, and new item pages.

**Relations:** Affects every form page: login, signup, new item, edit item, new conversation.

---

### `core/static/css/browse.css`

**Objective:** Style the browse page's two-column layout (sidebar + results grid).

**How it works:** `.browse-layout` is a CSS Grid with a fixed `200px` sidebar column and a `1fr` results column. The sidebar is `position: sticky` so it stays visible while scrolling through results. `.filter-list` styles the category links with an `.active` state that highlights the current category in brand blue.

**Relations:** Used only in `item/templates/item/items.html`.

---

### `core/static/css/detail.css`

**Objective:** Style the item detail page layout, price display, seller panel, and related items section.

**How it works:** `.detail-layout` is a 3:2 CSS Grid — image on the left, info panel on the right. `.detail-price` renders the price in a large bold brand-blue font. `.owner-notice` is a green alert shown only to the item's creator. `.related-section` is appended below the main layout.

**Relations:** Used only in `item/templates/item/detail.html`.

---

### `core/static/css/messaging.css`

**Objective:** Style the inbox list and the conversation thread (chat bubbles).

**How it works:** `.inbox-item` is a flex row with a thumbnail, text content, and a timestamp. `.message--mine` (sent by the current user) is right-aligned with a brand-blue background. `.message--theirs` is left-aligned with a white border card. `.reply-form` wraps the text input at the bottom of the thread.

**Relations:** Used in `conversation/templates/conversation/inbox.html` and `detail.html`.

---

### `core/static/css/footer.css`

**Objective:** Style the site footer.

**How it works:** Dark background (`#1c1c1c`) with a two-column grid (about text + links). A `.footer__bottom` strip contains the copyright line and is separated by a subtle dark border.

**Relations:** Used in `base.html`.

---

### `core/static/img/no-image.svg`

**Objective:** Provide a placeholder image shown when an item has no uploaded photo.

**How it works:** An inline SVG with a grey background, a simple image icon, and the text "No image". Served as a static file. All templates that render `item.image.url` first check `{% if item.image %}` and fall back to `{% static 'img/no-image.svg' %}` if no file is attached.

**Relations:** Referenced in `index.html`, `items.html`, `detail.html`, `dashboard/index.html`, and `conversation/inbox.html`.

---

## `item/` App

---

### `item/models.py`

**Objective:** Define the database schema for the two core marketplace entities: `Category` and `Item`.

**How it works:** Two Django `Model` subclasses. Each class maps to a database table. Field types (`CharField`, `FloatField`, `ForeignKey`, `ImageField`, `BooleanField`, `DateTimeField`) determine the column type in SQLite.

**Code walkthrough:**
```python
class Category(models.Model):
    name = models.CharField(max_length=255)

    class Meta:
        ordering = ('name',)          # alphabetically sorted by default
        verbose_name_plural = 'Categories'
```

```python
class Item(models.Model):
    category = models.ForeignKey(Category, related_name='items', on_delete=models.CASCADE)
    name     = models.CharField(max_length=255)
    description = models.TextField(blank=True, null=True)   # optional
    price    = models.FloatField()
    image    = models.ImageField(upload_to='item_images', blank=True, null=True)  # optional
    is_sold  = models.BooleanField(default=False)
    created_by = models.ForeignKey(User, related_name='items', on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)    # set once on creation
```

Key design decisions:
- `image` is `blank=True, null=True` — listing without a photo is allowed. Templates fall back to the placeholder SVG.
- `is_sold` lets sellers mark items without deleting them.
- `ForeignKey` to `User` with `on_delete=CASCADE` — deleting a user removes all their items.
- `related_name='items'` allows `category.items.all()` and `user.items.all()` shortcuts.

**Relations:** Imported by `item/views.py`, `item/forms.py`, `item/admin.py`, `core/views.py`, `dashboard/views.py`, and `conversation/models.py`.

---

### `item/forms.py`

**Objective:** Define the forms for creating and editing items.

**How it works:** Two `ModelForm` subclasses. `NewItemForm` exposes `category`, `name`, `description`, `price`, and `image`. `EditItemForm` exposes the same fields plus `is_sold` (so sellers can mark an item as sold after listing it) but removes `category` (category is set at creation and not changed).

**Code walkthrough:**
```python
class NewItemForm(forms.ModelForm):
    class Meta:
        model = Item
        fields = ('category', 'name', 'description', 'price', 'image',)
```

`ModelForm` automatically generates form fields matching the model's field types and runs model-level validation (`blank`, `null`, `max_length`) on `form.is_valid()`.

**Relations:** Used in `item/views.py` (`new` and `edit` views). Rendered in `item/templates/item/form.html` via `{{ form.as_p }}`.

---

### `item/views.py`

**Objective:** Handle all request/response logic for item listings — browsing, viewing, creating, editing, and deleting.

**How it works:** Five view functions, each mapped to a URL.

**Code walkthrough:**

`items` — browse page with optional search and category filter:
```python
def items(request):
    query = request.GET.get('query', '')
    category_id = request.GET.get('category', 0)
    items = Item.objects.filter(is_sold=False)
    if category_id:
        items = items.filter(category_id=category_id)
    if query:
        items = items.filter(Q(name__icontains=query) | Q(description__icontains=query))
```
`Q` objects allow OR conditions in Django queries. `icontains` is case-insensitive substring match.

`detail` — single item page with related items:
```python
def detail(request, pk):
    item = get_object_or_404(Item, pk=pk)
    related_items = Item.objects.filter(category=item.category, is_sold=False).exclude(pk=pk)[0:3]
```
`get_object_or_404` returns a 404 response if the item doesn't exist instead of crashing.

`new` and `edit` — both protected by `@login_required` and `@never_cache`. On GET, render a blank or pre-filled form. On valid POST, save and redirect. `edit` also uses `get_object_or_404(Item, pk=pk, created_by=request.user)` to prevent other users from editing someone else's item.

`delete` — fetches the item scoped to the current user, deletes it, redirects to dashboard.

**Relations:** Uses `Item`, `Category` from `item/models.py`, `NewItemForm`, `EditItemForm` from `item/forms.py`. Renders templates in `item/templates/item/`. Referenced by `puddle/urls.py` via `item/urls.py`.

---

### `item/urls.py`

**Objective:** Map URL patterns to item views.

**How it works:**
```python
app_name = 'item'
urlpatterns = [
    path('', views.items, name='items'),           # /items/
    path('new/', views.new, name='new'),            # /items/new/
    path('<int:pk>/', views.detail, name='detail'), # /items/42/
    path('<int:pk>/edit/', views.edit, name='edit'),
    path('<int:pk>/delete/', views.delete, name='delete'),
]
```
`<int:pk>` is a path converter that captures an integer from the URL and passes it as `pk` to the view.

**Relations:** Included by `puddle/urls.py` at the `/items/` prefix.

---

### `item/admin.py`

**Objective:** Make `Category` and `Item` editable through Django's admin interface at `/admin/`.

**How it works:**
```python
admin.site.register(Category)
admin.site.register(Item)
```
Registers both models with default admin views (list, create, edit, delete). This is how categories were added to the database before the seed migration was written.

---

### `item/migrations/`

**Objective:** Version-control the database schema and pre-populate data.

- `0001_initial.py` — creates the `item_category` and `item_item` tables.
- `0002_alter_category_options_item.py` — sets `ordering` and `verbose_name_plural` on `Category`.
- `0003_seed_categories.py` — inserts 10 default categories (Electronics, Furniture, Clothing & Accessories, Books & Stationery, Sports & Outdoors, Home & Garden, Vehicles & Parts, Toys & Games, Musical Instruments, Other) using `RunSQL`.

**Relations:** Applied by `python manage.py migrate`. Depend on each other in sequence.

---

### `item/templates/item/items.html`

**Objective:** Browse page — search bar, category sidebar, and item grid.

**How it works:** Extends `base.html`. Uses the `.browse-layout` CSS class (two-column grid). The sidebar contains a search form (`method="get"`) and a category list where the active category is highlighted. The main panel shows a `.grid-3` of item cards. Query params (`?query=...&category=...`) are preserved across filter changes.

---

### `item/templates/item/detail.html`

**Objective:** Show full details for a single item.

**How it works:** Two-column layout via `.detail-layout`. Left column: large item image. Right column: `.detail-panel` with name, price, seller, description, and action buttons. If the current user is the seller, Edit and Delete buttons appear. Otherwise, a "Contact seller" button links to `conversation:new`. Related items appear below in a 3-column grid.

---

### `item/templates/item/form.html`

**Objective:** Shared template for both creating and editing an item.

**How it works:** Receives a `title` variable (`'New item'` or `'Edit item'`) and a `form` object. Renders `{{ form.as_p }}` which outputs each field as a `<p>` with a `<label>` and `<input>`. The form uses `enctype="multipart/form-data"` to support file uploads for the image field.

---

## `dashboard/` App

---

### `dashboard/models.py`

**Objective:** Placeholder. Dashboard has no models — it is a filtered view over the `Item` model.

---

### `dashboard/views.py`

**Objective:** Show the logged-in user their own listings.

**How it works:**
```python
@login_required
def index(request):
    items = Item.objects.filter(created_by=request.user)
    return render(request, 'dashboard/index.html', {'items': items})
```
`@login_required` redirects anonymous users to `LOGIN_URL` (`/login/`). The query is scoped to `request.user` so users only ever see their own items.

**Relations:** Imports `Item` from `item/models.py`. Renders `dashboard/templates/dashboard/index.html`.

---

### `dashboard/urls.py`

**Objective:** Single URL pattern for the dashboard index.

```python
app_name = 'dashboard'
urlpatterns = [path('', views.index, name='index')]
```

**Relations:** Included by `puddle/urls.py` at the `/dashboard/` prefix.

---

### `dashboard/templates/dashboard/index.html`

**Objective:** Display the user's listings in a grid with a shortcut to create a new listing.

**How it works:** Extends `base.html`. Renders `.page-title` and a `.grid-3` of item cards. An empty state message with a link to `item:new` is shown when the user has no listings.

---

## `conversation/` App

---

### `conversation/models.py`

**Objective:** Store conversations between buyers and sellers, and the individual messages within each conversation.

**How it works:** Two models with a parent–child relationship.

```python
class Conversation(models.Model):
    item    = models.ForeignKey(Item, related_name='conversations', on_delete=models.CASCADE)
    members = models.ManyToManyField(User, related_name='conversations')
    created_at  = models.DateTimeField(auto_now_add=True)
    modified_at = models.DateTimeField(auto_now=True)   # updated every time a message is sent

    class Meta:
        ordering = ('-modified_at',)  # most recent conversation first in inbox
```

```python
class ConversationMessage(models.Model):
    conversation = models.ForeignKey(Conversation, related_name='messages', on_delete=models.CASCADE)
    content      = models.TextField()
    created_at   = models.DateTimeField(auto_now_add=True)
    created_by   = models.ForeignKey(User, related_name='created_messages', on_delete=models.CASCADE)
```

Design decisions:
- `members` is a `ManyToManyField` — a conversation has exactly two members (buyer + seller) but the M2M structure allows future group conversations.
- `modified_at = auto_now=True` on `Conversation` automatically updates whenever `conversation.save()` is called after a new message, ensuring the inbox sorts by most recent activity.
- Deleting an `Item` cascades to delete all its `Conversation`s (and their messages).

**Relations:** Imports `Item` from `item/models.py` and `User` from `django.contrib.auth`. Used by `conversation/views.py`, `conversation/admin.py`, and `conversation/forms.py`.

---

### `conversation/forms.py`

**Objective:** Provide a form for composing a message within a conversation.

**How it works:**
```python
class ConversationMessageForm(forms.ModelForm):
    class Meta:
        model = ConversationMessage
        fields = ('content',)
```
Only `content` is exposed — `conversation` and `created_by` are set programmatically in the view (not from user input), which prevents forged messages.

**Relations:** Used in `conversation/views.py` for both `new_conversation` and `detail`. Rendered in `conversation/templates/conversation/new.html` and `detail.html`.

---

### `conversation/views.py`

**Objective:** Handle inbox listing, reading a conversation thread, and starting a new conversation.

**How it works:** Three view functions, all protected by `@login_required`.

`inbox`:
```python
conversations = Conversation.objects.filter(members__in=[request.user.id])
```
Queries conversations where the current user is a member. The M2M `members__in` lookup handles this.

`detail` — renders a thread and processes reply POSTs:
```python
conversation = Conversation.objects.filter(members__in=[request.user.id]).get(pk=pk)
```
Scoping by `members__in` ensures users cannot view conversations they are not part of.

On POST:
```python
conversation_message.conversation = conversation
conversation_message.created_by = request.user
conversation_message.save()
conversation.save()   # triggers auto_now on modified_at, re-sorts inbox
```

`new_conversation` (decorated with `@never_cache`):
```python
if item.created_by == request.user:
    return redirect('dashboard:index')   # sellers can't message themselves
conversations = Conversation.objects.filter(item=item).filter(members__in=[request.user.id])
if conversations:
    return redirect('conversation:detail', pk=conversations.first().id)  # resume existing
```
This prevents duplicate conversations about the same item between the same two users.

**Relations:** Uses `Conversation`, `ConversationMessage` from `conversation/models.py`, `ConversationMessageForm` from `conversation/forms.py`, `Item` from `item/models.py`.

---

### `conversation/urls.py`

**Objective:** Map URL patterns for inbox, thread detail, and new conversation.

```python
app_name = 'conversation'
urlpatterns = [
    path('', views.inbox, name='inbox'),
    path('<int:pk>/', views.detail, name='detail'),
    path('new/<int:item_pk>/', views.new_conversation, name='new'),
]
```

**Relations:** Included by `puddle/urls.py` at the `/inbox/` prefix.

---

### `conversation/admin.py`

**Objective:** Register `Conversation` and `ConversationMessage` with the admin.

**Relations:** Imports from `conversation/models.py`.

---

### `conversation/templates/conversation/inbox.html`

**Objective:** List all conversations the current user is part of.

**How it works:** Loops over `conversations` (sorted newest first by `modified_at`). Each row is an `.inbox-item` flex container with a thumbnail of the item being discussed, the other member's username, item name, and the date. Clicking a row goes to the conversation thread.

---

### `conversation/templates/conversation/detail.html`

**Objective:** Show the full message thread and allow the user to send a reply.

**How it works:** Loops over `conversation.messages.all`. Each message gets either `.message--mine` (brand blue, right-aligned) or `.message--theirs` (white card, left-aligned) based on `message.created_by == request.user`. Below the thread, a `.reply-form` renders the `ConversationMessageForm`.

---

### `conversation/templates/conversation/new.html`

**Objective:** Form to send the first message in a conversation about an item.

**How it works:** A `.form-card` with the `ConversationMessageForm`. On submit, the view creates the `Conversation`, adds both users as members, and saves the message.

---

## `media/` Directory

Files uploaded by users (item images) land here at `media/item_images/<filename>`. This directory is created automatically by Django when the first image is uploaded. It is excluded from version control (should be in `.gitignore`).
