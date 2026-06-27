# Features, Tech Stack & Database Schema

---

## Website Features

### 1. Item Listings (Browse & Search)

**URL:** `/items/`

Users can browse all unsold items in a responsive 3-column card grid. A sidebar provides two filtering mechanisms that work together:
- **Free-text search** — matches against item name and description (case-insensitive, substring match).
- **Category filter** — narrows results to a specific category. The active category is highlighted in the sidebar.

Both filters are applied simultaneously via GET query parameters (`?query=bike&category=3`). The result count is shown above the grid. Clearing filters returns to the full listing.

---

### 2. Item Detail Page

**URL:** `/items/<id>/`

Shows a single item with:
- Large item photo (or placeholder if no image was uploaded).
- Item name, price (displayed prominently in brand blue), seller username, and category.
- Optional description.
- **If you are the seller:** Edit and Delete buttons.
- **If you are a buyer:** "Contact seller" button that starts or resumes a conversation.
- A "More in [category]" section showing up to 3 related items from the same category.

---

### 3. Create & Edit Listings

**URLs:** `/items/new/`, `/items/<id>/edit/`

Authenticated users can list items for sale by providing: category, name, description (optional), price, and an image (optional). The edit form additionally exposes an `is_sold` checkbox so sellers can mark items as sold without deleting them. Both pages are protected by `@login_required` and use `@never_cache` to prevent browser back-navigation from re-submitting the form.

---

### 4. Delete Listings

**URL:** `/items/<id>/delete/`

Only the item's creator can delete it. The view performs an ownership check (`get_object_or_404(Item, pk=pk, created_by=request.user)`) before deleting. After deletion the user is redirected to their dashboard.

---

### 5. User Authentication

**URLs:** `/signup/`, `/login/`, `/logout/`

- **Signup:** Creates a new user account with username, email, and password. Password confirmation and strength validation are enforced by Django's `UserCreationForm`.
- **Login:** Validates credentials and creates a session. Uses a custom `LoginForm` that extends Django's `AuthenticationForm`.
- **Logout:** Destroys the session and redirects to the homepage. Requires a POST request (CSRF-protected) — implemented as a form button in the user dropdown.
- **Session persistence:** The logged-in state is stored server-side in a session record (in the `django_session` table) and identified client-side by a signed `sessionid` cookie.

---

### 6. User Dropdown Menu

When logged in, the navbar shows a pill button with the user's initial (as an avatar) and their username. Clicking it reveals a dropdown with:
- Username and email (read-only header).
- Links to My Listings, Inbox, and Sell an item.
- A Log out button.

The dropdown is toggled by plain JavaScript — no framework.

---

### 7. Dashboard (My Listings)

**URL:** `/dashboard/`

A private page (login required) showing only the items listed by the current user. Includes a shortcut to create a new listing. Items link to their detail page where they can be edited or deleted.

---

### 8. Buyer–Seller Messaging (Conversations)

**URLs:** `/inbox/`, `/inbox/<id>/`, `/inbox/new/<item_id>/`

A full peer-to-peer messaging system between buyers and sellers:
- Clicking "Contact seller" on an item creates a new conversation (or resumes an existing one if the same buyer has already messaged about that item).
- Sellers cannot message themselves — the view redirects to the dashboard.
- The inbox lists all conversations sorted by most recent message, with a thumbnail of the item being discussed.
- The thread view renders messages as chat bubbles — the current user's messages appear right-aligned in brand blue; the other party's messages appear left-aligned in white.

---

### 9. Categories

10 pre-seeded categories (inserted via a data migration):
- Electronics
- Furniture
- Clothing & Accessories
- Books & Stationery
- Sports & Outdoors
- Home & Garden
- Vehicles & Parts
- Toys & Games
- Musical Instruments
- Other

Categories appear in the homepage grid, the browse sidebar filter, and the item detail page. They can be managed through the Django admin interface.

---

### 10. Placeholder Image Fallback

Items listed without an uploaded photo display a grey SVG placeholder image (`no-image.svg`) instead of crashing. Every template guards image rendering with `{% if item.image %}` before accessing `.url`.

---

### 11. Admin Interface

**URL:** `/admin/`

Django's built-in admin panel provides a full CRUD interface for all models: `Category`, `Item`, `Conversation`, `ConversationMessage`. Accessible only to superusers created via `python manage.py createsuperuser`.

---

### 12. Cache Control on Forms

All form views (`signup`, `login`, `new item`, `edit item`, `new conversation`) are decorated with `@never_cache`. This sends `Cache-Control: no-store` response headers, preventing browsers from caching the page and re-displaying old form data when the user presses the back button.

---

## Tech Stack

### Backend

| Technology | Version | Role |
|---|---|---|
| **Python** | 3.13 | Primary programming language |
| **Django** | 4.1.5 | Web framework — routing, ORM, templating, auth, sessions |
| **SQLite** | (bundled) | Relational database — stores all application data |
| **Pillow** | (latest) | Image processing library required by Django's `ImageField` |

### Frontend

| Technology | Role |
|---|---|
| **HTML5** | Page structure, semantic elements |
| **CSS3** | Custom hand-written styling — no frameworks |
| **Django Template Language (DTL)** | Server-side rendering, template inheritance, conditionals, loops |
| **Vanilla JavaScript** | User dropdown toggle (no libraries or frameworks) |
| **SVG** | No-image placeholder graphic |

### Infrastructure (Development)

| Tool | Role |
|---|---|
| `manage.py runserver` | Development web server |
| `db.sqlite3` | Local database file |
| `media/` directory | Local storage for uploaded images |
| Virtual environment (`venv/`) | Python dependency isolation |

---

## Frameworks & Libraries

### Django (4.1.5)

Django is a "batteries-included" Python web framework. Portal uses the following Django subsystems:

| Subsystem | How Portal uses it |
|---|---|
| **ORM (Object-Relational Mapper)** | All database queries — `Item.objects.filter(...)`, `Conversation.objects.get(...)` etc. |
| **Template Engine (DTL)** | All HTML rendering via `{% extends %}`, `{% block %}`, `{% for %}`, `{% if %}`, `{% url %}`, `{% static %}` |
| **URL Dispatcher** | `path()` and `include()` in `urls.py` files |
| **Forms** | `ModelForm`, `UserCreationForm`, `AuthenticationForm` for validation and rendering |
| **Authentication** | `@login_required`, `LoginView`, `LogoutView`, `request.user`, password hashing |
| **Sessions** | Server-side session storage via `django.contrib.sessions` |
| **CSRF Protection** | `CsrfViewMiddleware` + `{% csrf_token %}` in every POST form |
| **Static Files** | `django.contrib.staticfiles` + `{% load static %}` + `{% static 'path' %}` |
| **Media Files** | `MEDIA_ROOT`, `MEDIA_URL`, `ImageField`, `upload_to` |
| **Admin** | `admin.site.register()` for all models |
| **Migrations** | Schema versioning via `makemigrations` / `migrate` |
| **`get_object_or_404`** | Safe object fetching — returns 404 instead of 500 on missing records |
| **`Q` objects** | OR queries in the item search (`Q(name__icontains=query) \| Q(description__icontains=query)`) |
| **`never_cache`** | `Cache-Control: no-store` header on all form views |

---

## Programming Languages

| Language | Where used | Purpose |
|---|---|---|
| **Python** | All `.py` files | Models, views, forms, URLs, settings, migrations |
| **HTML** | All `.html` template files | Page structure and Django template tags |
| **CSS** | `core/static/css/*.css` | Visual styling |
| **JavaScript** | Inline `<script>` in `base.html` | User dropdown open/close behaviour |
| **SQL** | `item/migrations/0003_seed_categories.py` | Raw SQL via `RunSQL` to seed category data |

---

## Backend Architecture

Portal follows Django's **MVT (Model–View–Template)** pattern, which is Django's variant of MVC:

```
Browser → URL Dispatcher → View → Model (database)
                                ↓
                           Template (HTML)
                                ↓
                           Browser
```

| Layer | Django component | Files |
|---|---|---|
| **Model** | `models.py` in each app | `item/models.py`, `conversation/models.py` |
| **View** | `views.py` in each app | Controller logic — queries, form processing, redirects |
| **Template** | `templates/` in each app | HTML rendered with context data from views |
| **URL** | `urls.py` in each app + `puddle/urls.py` | Maps request paths to view functions |
| **Form** | `forms.py` in each app | Input validation and HTML widget rendering |

### Request Lifecycle Example

A user visits `/items/42/`:

1. Django's WSGI server receives the HTTP GET request.
2. `puddle/urls.py` matches `items/` prefix, delegates to `item/urls.py`.
3. `item/urls.py` matches `<int:pk>/`, calls `item.views.detail(request, pk=42)`.
4. `AuthenticationMiddleware` has already attached `request.user` from the session.
5. `views.detail` calls `get_object_or_404(Item, pk=42)` — queries the database.
6. `views.detail` queries related items from the same category.
7. `render()` loads `item/templates/item/detail.html`, which `{% extends 'core/base.html' %}`.
8. The template engine processes all `{% %}` tags and `{{ }}` variables.
9. Django sends the rendered HTML as an HTTP 200 response.
10. The browser loads CSS files (`/static/css/*.css`) in separate requests.

---

## Database Schema

Portal uses **SQLite** as its database. Django's ORM creates and manages the tables via migrations. Below is the complete schema of application tables.

---

### `item_category`

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Auto-generated row ID |
| `name` | VARCHAR(255) | NOT NULL | Category name (e.g. "Electronics") |

**Indexes:** Default primary key index.

---

### `item_item`

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Auto-generated row ID |
| `name` | VARCHAR(255) | NOT NULL | Item title |
| `description` | TEXT | NULL, BLANK | Optional longer description |
| `price` | REAL | NOT NULL | Price as a floating point number |
| `image` | VARCHAR(100) | NULL, BLANK | Relative path to image file under `media/` |
| `is_sold` | BOOLEAN | NOT NULL, DEFAULT FALSE | Whether the item has been sold |
| `created_at` | DATETIME | NOT NULL | Set automatically on creation |
| `category_id` | INTEGER | FK → `item_category.id`, CASCADE | The item's category |
| `created_by_id` | INTEGER | FK → `auth_user.id`, CASCADE | The user who listed the item |

**Indexes:** `category_id`, `created_by_id` (auto-created for foreign keys).

---

### `conversation_conversation`

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Auto-generated row ID |
| `created_at` | DATETIME | NOT NULL | When the conversation was started |
| `modified_at` | DATETIME | NOT NULL | Updated every time a message is sent — used to sort inbox |
| `item_id` | INTEGER | FK → `item_item.id`, CASCADE | The item being discussed |

**Indexes:** `item_id`.

---

### `conversation_conversation_members` (Many-to-Many join table)

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Auto-generated row ID |
| `conversation_id` | INTEGER | FK → `conversation_conversation.id`, CASCADE | The conversation |
| `user_id` | INTEGER | FK → `auth_user.id`, CASCADE | A member (buyer or seller) |

**Unique constraint:** `(conversation_id, user_id)` — a user appears in a conversation only once.

---

### `conversation_conversationmessage`

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Auto-generated row ID |
| `content` | TEXT | NOT NULL | The message body |
| `created_at` | DATETIME | NOT NULL | When the message was sent |
| `conversation_id` | INTEGER | FK → `conversation_conversation.id`, CASCADE | Parent conversation |
| `created_by_id` | INTEGER | FK → `auth_user.id`, CASCADE | The user who sent the message |

**Indexes:** `conversation_id`, `created_by_id`.

---

### Django Built-in Tables (auto-created)

| Table | Purpose |
|---|---|
| `auth_user` | User accounts — username, email, hashed password, is_staff, is_superuser |
| `auth_permission` | Fine-grained permissions |
| `auth_group` | User groups |
| `django_session` | Server-side session storage (keyed by session cookie) |
| `django_content_type` | Tracks model types (used by admin and permissions) |
| `django_migrations` | Records which migrations have been applied |
| `django_admin_log` | Audit log of admin actions |

---

### Entity Relationship Diagram (text)

```
auth_user ──────────────────────────────────────────┐
    │                                                │
    │ created_by (FK)                                │ created_by (FK)
    ▼                                                ▼
item_item ──── category_id (FK) ──► item_category   conversation_conversationmessage
    │                                                        │
    │ item_id (FK)                                           │ conversation_id (FK)
    ▼                                                        ▼
conversation_conversation ◄────────────────────────────────┘
    │
    │ (M2M)
    ▼
conversation_conversation_members
    │
    └── user_id (FK) → auth_user
```

---

## Security Features

| Feature | Implementation |
|---|---|
| **CSRF Protection** | `CsrfViewMiddleware` validates a token on every POST. `{% csrf_token %}` injects it into forms. |
| **Password Hashing** | Django hashes passwords with PBKDF2+SHA256 before storing. Plain text is never saved. |
| **Authentication Guard** | `@login_required` redirects unauthenticated users to `/login/` before they can access protected views. |
| **Ownership Checks** | Item edit/delete and conversation detail queries are scoped to the current user — a user cannot modify another's data. |
| **Session Signing** | The `sessionid` cookie value is signed using `SECRET_KEY` — it cannot be forged. |
| **XSS Protection** | Django's template engine escapes all `{{ variable }}` output by default. |
| **Clickjacking Protection** | `XFrameOptionsMiddleware` sets `X-Frame-Options: DENY`. |
| **No Cached Sensitive Pages** | `@never_cache` on form views prevents browsers from caching pages that contain or recently contained sensitive data. |
