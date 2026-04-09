# PetRescue_and_management_portal
PetRescue is a backend-driven web application built using Django and Django REST Framework to streamline pet rescue and adoption processes, featuring modular architecture, REST APIs, and database integration.
# PetRescue 🐾

PetRescue is a backend web application built using Django and Django REST Framework to manage pet rescue and adoption processes.

## 🔧 Tech Stack
- Python
- Django
- Django REST Framework
- PostgreSQL

## 📌 Features
- User authentication and management
- Pet listing and adoption system
- Feedback handling
- Modular app-based architecture

## 🚀 Setup Instructions

1. Clone the repository
2. Install dependencies:
   pip install -r requirements.txt
3. Configure database (PostgreSQL or SQLite)
4. Run migrations:
   python manage.py migrate
5. Start server:
   python manage.py runserver

## 📁 Project Structure
- users/ → user management
- pets/ → pet data & adoption
- core/ → main logic
- dashboard/ → admin features
- feedback/ → user feedback system
