# Portal

A peer-to-peer marketplace web application built with Django. Users can list items for sale, browse and search listings by category, and communicate directly with sellers through a built-in messaging system.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Database](#database)
- [Documentation](#documentation)

---

## Overview

Portal is a server-side rendered Django web application that lets users buy and sell items locally. It supports user authentication, item listings with image uploads, category-based browsing, free-text search, and a buyer-seller conversation system. The frontend is built with hand-written CSS — no third-party UI frameworks.

---

## Features

- User registration, login, and logout with session-based authentication
- Create, edit, and delete item listings with optional image upload
- Browse all listings with free-text search and category filtering
- Item detail page with related listings and a contact seller button
- Direct messaging between buyers and sellers per item
- Personal dashboard showing only the current user's listings
- 10 pre-seeded categories via data migration
- Placeholder image fallback for listings without an uploaded photo
- Cache-control headers on all form views to prevent stale back-navigation

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.13 |
| Framework | Django 4.1.5 |
| Database | SQLite |
| Image handling | Pillow |
| Templating | Django Template Language (DTL) |
| Styling | Custom CSS (no frameworks) |
| JavaScript | Vanilla JS (user dropdown only) |

---

## Project Structure

```
puddle/
├── manage.py
├── db.sqlite3
├── puddle/               # project configuration (settings, root URLs)
├── core/                 # homepage, authentication, base template
├── item/                 # item listings — browse, detail, create, edit, delete
├── dashboard/            # logged-in user's own listings
├── conversation/         # buyer-seller messaging
├── media/                # uploaded item images (runtime-generated)
├── docs/                 # project documentation
└── core/static/css/      # hand-written CSS split by concern
```

Each app contains its own `models.py`, `views.py`, `urls.py`, `forms.py`, `admin.py`, and `templates/` directory.

---

## Getting Started

### Prerequisites

- Python 3.10 or higher
- pip

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd puddle
   ```

2. Create and activate a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install django==4.1.5 pillow
   ```

4. Apply migrations (creates the database and seeds categories):
   ```bash
   python manage.py migrate
   ```

5. Create a superuser to access the admin panel:
   ```bash
   python manage.py createsuperuser
   ```

6. Start the development server:
   ```bash
   python manage.py runserver
   ```

7. Open your browser at `http://127.0.0.1:8000/`

The admin panel is available at `http://127.0.0.1:8000/admin/`.

---

## Database

Portal uses SQLite. The database file (`db.sqlite3`) is created automatically on first migration. The main application tables are:

| Table | Description |
|---|---|
| `item_category` | Item categories (10 seeded by default) |
| `item_item` | Listings — name, price, description, image, seller, category |
| `conversation_conversation` | A thread between a buyer and seller about an item |
| `conversation_conversationmessage` | Individual messages within a conversation |
| `auth_user` | User accounts (Django built-in) |
| `django_session` | Server-side session storage (Django built-in) |

---

## Documentation

Detailed documentation is in the `docs/` directory:

- `docs/01-repository-structure.md` — full directory layout and why it is structured this way
- `docs/02-file-by-file-reference.md` — objective, technical explanation, and cross-file relationships for every file in the project
- `docs/03-features-and-tech-stack.md` — all features, tech stack, backend architecture, request lifecycle, database schema, and security overview
