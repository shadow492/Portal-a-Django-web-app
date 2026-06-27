# Repository Structure

## Overview

Portal is a Django web application structured using Django's **app-based architecture**. The project is split into multiple self-contained apps, each responsible for a distinct domain of the application. This is the standard and recommended Django convention — it keeps code modular, each concern is isolated, and apps can in principle be reused independently.

---

## Top-Level Directory Layout

```
puddle/                          ← project root (git repo)
│
├── manage.py                    ← Django's CLI entrypoint
├── db.sqlite3                   ← SQLite database file (auto-generated)
│
├── puddle/                      ← project configuration package
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── core/                        ← app: homepage, auth, signup/login
├── item/                        ← app: item listings (CRUD)
├── dashboard/                   ← app: logged-in user's own listings
├── conversation/                ← app: buyer–seller messaging
│
├── media/                       ← uploaded files (item images)
│   └── item_images/
│
└── docs/                        ← project documentation (this folder)
    ├── 01-repository-structure.md
    ├── 02-file-by-file-reference.md
    └── 03-features-and-tech-stack.md
```

---

## The `puddle/` Configuration Package

```
puddle/
├── __init__.py      ← marks the directory as a Python package
├── settings.py      ← all project-wide configuration
├── urls.py          ← root URL dispatcher
├── asgi.py          ← ASGI server entrypoint (async)
└── wsgi.py          ← WSGI server entrypoint (sync, used in dev)
```

This package holds no business logic — only project-level wiring. Django requires one such package per project. It is named `puddle` because the project was originally generated with `django-admin startproject puddle`.

---

## Django Apps

Each of the four apps below follows the same internal layout:

```
<app>/
├── __init__.py       ← Python package marker
├── apps.py           ← app config (name, label)
├── models.py         ← database models (tables)
├── views.py          ← request handlers (controller logic)
├── urls.py           ← URL patterns for this app
├── forms.py          ← form definitions and validation
├── admin.py          ← registers models with Django admin
├── tests.py          ← test suite (empty by default)
├── migrations/       ← auto-generated database migration files
└── templates/        ← HTML templates rendered by this app's views
    └── <app>/
        └── *.html
```

### Why this layout?

Django calls this the **"app per concern"** pattern. Each app owns its models, views, URLs, forms, and templates. This means:

- You can reason about item logic entirely inside `item/` without looking elsewhere.
- URL namespacing (`app_name = 'item'`) prevents name collisions across apps.
- Templates are stored under `templates/<app>/` so Django's template loader can find them without ambiguity even when `APP_DIRS = True`.

---

## `core/` App

```
core/
├── models.py         ← empty (no domain models; uses Django's built-in User)
├── views.py          ← homepage, contact, signup
├── urls.py           ← routes: /, /contact/, /signup/, /login/, /logout/
├── forms.py          ← LoginForm, SignupForm
├── admin.py          ← empty
└── templates/core/
    ├── base.html     ← shared layout (navbar, footer, CSS links)
    ├── index.html    ← homepage
    ├── contact.html  ← contact page
    ├── login.html    ← login form
    └── signup.html   ← signup form
```

`core` is the entry point of the site. It owns the base template that every other template inherits from, and it manages authentication (login/logout/signup).

---

## `item/` App

```
item/
├── models.py         ← Category, Item models
├── views.py          ← items list, detail, new, edit, delete
├── urls.py           ← routes: /items/, /items/new/, /items/<pk>/, etc.
├── forms.py          ← NewItemForm, EditItemForm
├── admin.py          ← registers Category and Item
├── migrations/
│   ├── 0001_initial.py
│   ├── 0002_alter_category_options_item.py
│   └── 0003_seed_categories.py   ← populates 10 default categories
└── templates/item/
    ├── items.html    ← browse/search page
    ├── detail.html   ← single item page
    └── form.html     ← shared create/edit form
```

This is the core domain of the marketplace — every listing lives here.

---

## `dashboard/` App

```
dashboard/
├── models.py         ← empty (queries Item model from item app)
├── views.py          ← index: shows current user's listings
├── urls.py           ← route: /dashboard/
└── templates/dashboard/
    └── index.html    ← user's personal listing management page
```

Dashboard has no models of its own. It is a filtered view over the `Item` model, scoped to `request.user`.

---

## `conversation/` App

```
conversation/
├── models.py         ← Conversation, ConversationMessage models
├── views.py          ← inbox, detail (thread), new_conversation
├── urls.py           ← routes: /inbox/, /inbox/<pk>/, /inbox/new/<item_pk>/
├── forms.py          ← ConversationMessageForm
├── admin.py          ← registers Conversation and ConversationMessage
├── migrations/
│   └── 0001_initial.py
└── templates/conversation/
    ├── inbox.html    ← list of all conversations
    ├── detail.html   ← single conversation thread
    └── new.html      ← start a conversation about an item
```

---

## `media/` Directory

```
media/
└── item_images/      ← uploaded item photos land here
```

Generated at runtime when users upload images. Controlled by `MEDIA_ROOT` and `MEDIA_URL` in `settings.py`. Not committed to version control.

---

## `core/static/` Directory

```
core/static/
├── css/
│   ├── base.css        ← reset, design tokens, typography, buttons, grids
│   ├── navbar.css      ← navigation bar and user dropdown
│   ├── cards.css       ← item cards, category cards, hero section
│   ├── forms.css       ← form inputs, labels, error states
│   ├── browse.css      ← browse page sidebar and search bar
│   ├── detail.css      ← item detail page layout
│   ├── messaging.css   ← inbox list and conversation thread
│   └── footer.css      ← site footer
└── img/
    └── no-image.svg    ← placeholder shown when an item has no photo
```

Static files are served by Django's `staticfiles` app in development. CSS is split by concern so each file stays focused and easy to modify independently.

---

## Why Django's App Structure?

| Principle | How it applies |
|---|---|
| **Separation of concerns** | Each app owns one domain: listings, auth, messaging, dashboard |
| **DRY (Don't Repeat Yourself)** | `base.html` is inherited by all templates; form widgets centralised in `forms.py` |
| **Encapsulation** | URL namespacing means `item:detail` and `conversation:detail` cannot clash |
| **Discoverability** | Any developer can open `item/` and understand the full lifecycle of a listing |
| **Extensibility** | New features (e.g. reviews, payments) would be added as new apps without touching existing ones |
