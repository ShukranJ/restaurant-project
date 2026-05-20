# KOHANA Restaurant Reservation System

KOHANA is a Django-based restaurant reservation system. Customers can browse the restaurant website, make table reservations, and receive confirmation after a successful booking. Staff members can manage reservations, menu items, and blog posts through the Django Admin panel.

## Technology Stack

- Python
- Django
- SQLite
- HTML / CSS
- Django Templates
- Django Admin
- Django Jazzmin

## Main Features

- Customer reservation form
- Reservation validation and error handling
- Reservation success page
- Admin reservation management
- Menu item management
- Blog post management

## How to Run the Project

Follow these steps to run the project locally.

### 1. Open the Project Folder

```bash
cd restaurant-project
```

### 2. Create and Activate a Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply Database Migrations

```bash
python manage.py migrate
```

### 5. Create an Admin User

```bash
python manage.py createsuperuser
```

Follow the terminal instructions to create a username, email address, and password. This account will be used to log in to the Django Admin panel.

### 6. Start the Development Server

```bash
python manage.py runserver
```

### 7. Open the Website

Open the following address in a browser:

```text
http://127.0.0.1:8000/
```

Reservation page:

```text
http://127.0.0.1:8000/reservation/
```

Admin panel:

```text
http://127.0.0.1:8000/admin/
```

Log in to the admin panel using the admin account created with `createsuperuser`.

## Project Structure

```text
restaurant-project/
├── Kohana/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── core/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── admin.py
├── templates/
├── static/
├── requirements.txt
├── manage.py
└── db.sqlite3
```

## Multi-tier Architecture

The project follows a 3-tier Django MVT architecture:

- **Presentation Tier:** Django templates and static CSS render the user interface.
- **Application Tier:** Django views, URL routing, and validation logic process user requests.
- **Data Tier:** Django models and the ORM store and retrieve data from SQLite.

## Admin Access

The admin panel is used by restaurant staff to manage:

- Reservations
- Menu items
- Blog posts

Staff can search, filter, add, edit, and delete records through Django Admin.
