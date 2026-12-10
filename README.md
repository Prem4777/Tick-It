# TickIt — Event Ticketing Platform

A Django-based event ticketing platform with reservation management, QR-based ticket validation, and organizer tools.

## Overview

TickIt allows event organizers to create events, manage ticket categories, and track attendance. Attendees can browse published events, reserve tickets, and complete purchases through a cart-based checkout system.

The reservation system uses time-limited holds to manage ticket availability. Database transactions and write-lock-first operations are used to handle concurrent reservations and prevent inventory from being oversold.

Each purchased ticket receives a unique code and an associated QR code, which organizers can validate during event check-in.

## Features

### User Management
- User registration, login, and logout.
- Separate Organizer and Attendee roles.
- Role-based access control for organizer operations.

### Event Management
- Create and manage venues and events.
- Support for draft, published, and cancelled events.
- Multiple ticket categories with separate pricing and allocation.
- Capacity validation across venues, events, and ticket categories.
- Public event listing for published events.

### Reservations and Checkout
- Cart-based ticket reservations.
- 10-minute reservation holds.
- Automatic expiration of stale reservations.
- Availability calculated using sold tickets and active reservations.
- Transactional checkout that converts reservations into individual ticket records.
- Protection against duplicate checkout and expired reservations.

### Ticket Management
- Unique ticket codes generated using Python's `secrets` module.
- Individual QR code generation for every ticket.
- Ticket dashboard for attendees.
- Ticket status tracking: active, used, refunded, and cancelled.

### Check-in
- QR code and ticket-code validation.
- Single-ticket check-in.
- Bulk check-in for multiple attendees.
- Validation of ticket status to prevent repeated admissions.

### Organizer Tools
- Bulk VIP guest registration through CSV uploads.
- Automatic placeholder account creation for guests without existing accounts.
- Per-row validation and error reporting during imports.
- Waitlist management with automatic promotion when tickets become available.

### Background Processing
- Celery integration with Redis.
- Asynchronous waitlist promotion and refund-related processing.
- Management command for expiring reservations.
- Support for scheduled reservation cleanup.

## Technical Implementation

### Concurrency Control

SQLite does not provide effective row-level locking through Django's `select_for_update()`. Consequently, simply reading ticket availability inside a transaction is insufficient to prevent concurrent reservations from exceeding the available inventory.

TickIt uses a write-lock-first approach. Before checking availability, it performs a no-op update on the relevant ticket category. This acquires SQLite's reserved write lock before the availability check, serializing competing write operations.

```python
with transaction.atomic():
    TicketType.objects.filter(pk=ticket_type_id).update(
        quantity_sold=F("quantity_sold")
    )

    ticket_type = TicketType.objects.select_for_update().get(
        pk=ticket_type_id
    )

    # Check availability and create reservation
```

The same approach is applied during checkout to protect the conversion of active reservations into tickets.

### Capacity Validation

Capacity is validated at multiple levels:

- Venue capacity must accommodate the event allocation.
- Event allocation must accommodate the combined ticket allocations.
- Ticket quantities cannot be reduced below sold tickets and active reservations.

These checks are implemented at the model and service levels.

### Ticket Generation

Each ticket is assigned a unique token generated using `secrets.token_urlsafe(24)`. A collision check ensures that the generated code is not already present in the database.

QR images are generated using the `qrcode` library and stored in the application's media directory.

## Architecture

```text
ticketing_platform/
├── manage.py
├── requirements.txt
├── celery.py
├── config/
│   ├── settings.py
│   ├── urls.py
│   └── jinja2.py
├── apps/
│   ├── accounts/
│   │   ├── models.py
│   │   ├── views.py
│   │   └── decorators.py
│   ├── events/
│   │   ├── models.py
│   │   ├── views.py
│   │   └── tasks.py
│   └── tickets/
│       ├── models.py
│       ├── views.py
│       └── services.py
├── templates/
│   └── jinja2/
└── static/
    └── css/
```

## Data Model

| Model | Responsibility |
|---|---|
| Profile | User roles and profile information |
| Venue | Venue details and maximum capacity |
| Event | Event information, organizer, allocation, and status |
| TicketType | Ticket categories, pricing, and inventory |
| Reservation | Temporary ticket holds and expiration |
| Ticket | Individual ticket records and QR images |
| WaitlistEntry | Waitlist position and promotion status |

## Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.14 | Application language |
| Django 6.1 | Backend framework and ORM |
| Jinja2 3.1.6 | Template rendering |
| SQLite | Database |
| Celery 5.6.3 | Background task processing |
| Redis 8.1.0 | Celery broker and result backend |
| qrcode 8.2 | QR code generation |
| Pillow 12.3.0 | Image processing |

## Getting Started

### Prerequisites

- Python 3.14
- Redis (required for Celery tasks)

### Installation

Clone the repository:

```bash
git clone https://github.com/shlok-angale/Tick-It.git
cd Tick-It/ticketing_platform
```

Create and activate a virtual environment:

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Database Setup

```bash
python manage.py migrate
python manage.py createsuperuser
```

### Start the Development Server

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser.

### Start the Celery Worker

In a separate terminal:

```bash
celery -A ticketing_platform worker --loglevel=info
```

### Expire Reservations

Run the following command to release expired reservations:

```bash
python manage.py expire_reservations
```

This command can also be scheduled using cron or Celery Beat.

### Import VIP Guests

Upload a CSV file through the organizer's event management page.

Expected format:

```csv
email,full_name,ticket_type
alice@example.com,Alice Johnson,GA
bob@example.com,Bob Smith,VIP
```

The `ticket_type` column is optional. When omitted, the importer uses the first available ticket category.

## Testing

Run the test suite:

```bash
python manage.py test
```

On Windows, remove a stale test database if necessary:

```powershell
Remove-Item test_db.sqlite3 -ErrorAction SilentlyContinue
python manage.py test
```

The project currently includes **61 tests** covering:

- Venue and event capacity validation.
- Ticket allocation constraints.
- Concurrent reservation attempts.
- Checkout and reservation conversion.
- Duplicate checkout prevention.
- Expired reservation handling.
- QR code generation.
- Waitlist promotion.
- Organizer and attendee workflows.

Concurrency tests use a file-based SQLite database and multiple threads to exercise simultaneous reservation attempts.

## License

This project is licensed under the MIT License.
