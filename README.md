# Vast Academy Management System

Registers students, instructors and staff for three departments (English, Computer Studies, Dar-ul-Quran), gives everyone an automatic unique ID, and prints ID cards.

Stack: Python, Django, PostgreSQL, HTML, CSS, JavaScript.

## Setup

1. Create the database in PostgreSQL:
   ```sql
   CREATE DATABASE vast_academy;
   ```
2. Install and configure:
   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   cp .env.example .env            # then edit DB password, secret key, academy address/phone
   python manage.py migrate        # also creates the three departments
   python manage.py createsuperuser
   python manage.py runserver
   ```
3. Open http://127.0.0.1:8000/ and sign in.

## Your logo

Replace `academy/static/academy/img/logo.png` with your logo (square PNG with a transparent or white background works best). It appears on the login page, the top bar and every ID card. A placeholder "VA" logo is included.

## ID numbers

Format: `DEPT-ROLE-YY-NNNN`

| Example | Meaning |
|---|---|
| `ENG-S-26-0001` | English department, Student, joined 2026, number 1 |
| `CMP-T-26-0003` | Computer Studies, Instructor |
| `DQ-S-26-0012` | Dar-ul-Quran, Student |
| `VA-F-26-0001` | School-wide Staff member (no department) |

Each department/role/year has its own counter, so numbers never repeat and the ID never changes after the record is saved, even if the person moves departments.

## Who can see what

* **Superusers** and users with a profile whose department is empty (the manager) see all three departments and can delete records.
* A user linked to **one department** sees and edits only that department's records.
* A user with no profile sees nothing.

Set this in **Admin → Users → (user) → Department access**.

## Daily use

* **Admin site** (`/admin/`): add courses per department, create logins, adjust department colours (used on ID cards).
* **Dashboard**: counts per department with quick "+ Student / Instructor / Staff" buttons.
* **Students / Instructors / Staff**: search, filter by department and status, register, edit.
* **ID cards**: open a record → *ID card*, or tick several rows → *Print selected ID cards*, or *Print all* for the current filter. Cards print at credit-card size (CR80), 9 per A4 page, fronts then mirrored backs for double-sided printing. Use the browser's "Save as PDF" if you want a PDF, and enable "Background graphics".
* **QR code** on the back opens a verification page (login required) showing name, role, department and whether the person is active.

## Production notes

* Set `DJANGO_DEBUG=0`, a long random `DJANGO_SECRET_KEY`, and `DJANGO_ALLOWED_HOSTS`.
* Run `python manage.py collectstatic` and serve `/static/` and `/media/` with nginx (or similar) behind gunicorn.
* Back up the PostgreSQL database and the `media/` folder (photos).

## Tests

```bash
DB_ENGINE=sqlite python manage.py test academy
```
