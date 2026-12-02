# E-commerce Product API (Django REST Framework)

Capstone project for the **ALX Back-End (BE)** programme.

This repository contains a Django REST Framework API for managing **products**, **categories**, **orders**, and **reviews**, with **JWT authentication**.

## Project structure

> The Django project lives inside the `Ecommerce_api/` directory.

- `README.md` (this file)
- `Ecommerce_api/`
- `manage.py`
- `Ecommerce_api/` (Django project settings/urls)
- `product/` (main app: models, serializers, views, urls)
- `db.sqlite3` (local dev database — SQLite is used for local development and should not be treated as production storage)
- `Ecommerce_api/requirements.txt` (project dependencies)

## Features

- Products CRUD
- Categories CRUD (and list products by category)
- Orders CRUD (placing an order reduces product stock)
- Reviews CRUD
- Users CRUD
- JWT authentication (access + refresh tokens)

## Tech stack

- Python
- Django
- Django REST Framework
- `djangorestframework-simplejwt` (JWT auth)
- `django-filter`

## Setup (local)

### 1) Clone the repo

```bash
git clone https://github.com/medob6/E-commerce-Product-API.git
cd E-commerce-Product-API
```

### 2) Create & activate a virtual environment

```bash
python -m venv .venv
# Linux/Mac:
source .venv/bin/activate
# Windows (PowerShell):
# .venv\Scripts\Activate.ps1
```

### 3) Install dependencies

```bash
pip install -r Ecommerce_api/requirements.txt
```

### 4) Run migrations and start the server

```bash
cd Ecommerce_api
python manage.py migrate
python manage.py runserver
```
