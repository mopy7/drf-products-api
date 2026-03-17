# DRF Products API

A simple Django REST Framework project for managing products.

## 🚀 Features
- Create, read, update, delete products
- REST API using Django REST Framework
- Browsable API interface

## 🛠 Tech Stack
- Python
- Django
- Django REST Framework
- SQLite (default)

## 📦 Setup

```bash
git clone <your-repo-url>
cd drf-products-api

python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

pip install -r requirements.txt

python manage.py migrate
python manage.py runserver
```

## 🧷 API Endpoints

```bash
GET /api/products/

POST /api/products/

PUT /api/products/{id}/

DELETE /api/products/{id}/
```
