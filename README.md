# SwiftCare - Hospital Management System

**SwiftCare** is a Django-based web application designed to streamline hospital operations by managing patient records, doctor specializations, and appointment scheduling.

---

## Features

* **Doctor Management**: Track doctor details, addresses, and specializations (Cardiology, Dermatology, Psychology, etc.).
* **Patient Portal**: Manage patient registration, symptoms tracking, and assigned doctors.
* **Appointment System**: Schedule and track appointments with support for both **Physical** and **Online** consultations.
* **Billing & Discharge**: Automated calculation of room charges, medicine costs, and doctor fees upon patient discharge.
* **Status Tracking**: Real-time approval status for doctors and appointments.

## Tech Stack

* **Backend**: Django 3.0.5+
* **Database**: SQLite (Development) / PostgreSQL (Production)
* **Frontend**: HTML, CSS, JavaScript (Django Templates)

##  Database Schema

The project uses a structured relational database with the following core models:

* **Doctor**: Includes department choices and status verification.
* **Patient**: Linked to Django's User model for authentication.
* **Appointment**: Tracks date, description, and consultation type (Online/Physical).
* **PatientDischargeDetails**: Stores a snapshot of the final bill and treatment history.

##  Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/mikemusyoki/SwiftCare.git](https://github.com/mikemusyoki/SwiftCare.git)
    cd SwiftCare
    ```

2.  **Create a virtual environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Apply migrations:**
    ```bash
    python manage.py migrate
    ```

5.  **Run the server:**
    ```bash
    python manage.py runserver
    ```
