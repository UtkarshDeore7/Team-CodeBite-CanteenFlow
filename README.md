# CanteenFlow — Smart Campus Pre-Order & Live Queue Analytics Platform

<p align="left">
  <img src="https://img.shields.io/badge/Python-0F172A?style=flat-square&logo=python&logoColor=3B82F6" alt="Python" />
  <img src="https://img.shields.io/badge/Flask_Blueprints-0F172A?style=flat-square&logo=flask&logoColor=E2E8F0" alt="Flask Blueprints" />
  <img src="https://img.shields.io/badge/MySQL-0F172A?style=flat-square&logo=mysql&logoColor=3B82F6" alt="MySQL" />
  <img src="https://img.shields.io/badge/ES6_AJAX-0F172A?style=flat-square&logo=javascript&logoColor=38BDF8" alt="ES6 AJAX" />
  <img src="https://img.shields.io/badge/Web_Speech_API-0F172A?style=flat-square&color=8B5CF6" alt="Web Speech API" />
  <img src="https://img.shields.io/badge/License-MIT-0F172A?style=flat-square&color=8B5CF6" alt="MIT License" />
</p>

A full-stack campus pre-ordering, live kitchen queue analytics, and financial reconciliation platform built to eliminate peak-hour canteen congestion, regulate kitchen throughput, and automate counter pickup announcements.

---

## Platform Preview

| Student Menu Portal (Dark Mode) | Student Menu Portal (Light Mode) |
| :---: | :---: |
| ![Student Menu Dark Mode](./docs/canteenflow_menu_dark.png) | ![Student Menu Light Mode](./docs/canteenflow_menu_light.png) |

| Campus Pre-Order Login | Student Account Registration |
| :---: | :---: |
| ![Login Portal](./docs/canteenflow_login.png) | ![Registration Portal](./docs/canteenflow_register.png) |

---

## System Architecture & Order Lifecycle

    [ Student Portal ]         [ Kitchen Staff Ops (/staff/dashboard) ]       [ Public TV Display (/queue) ]
    • Pure Veg Menu & Cart     • Live Fulfillment Pipeline                    • Split-Screen Token Board
    • Rush-O-Meter & Roulette  • Stock Availability Toggles                   • Web Speech API TTS Chime
    • 2-Order Concurrency Cap  • Sales Analytics & CSV Reconciliation         • Cache-Busting JSON Polling
             │                                    │                                        │
             └─────────────────────────► [ Flask Application (app.py) ] ◄──────────────────┘
                                                      │
                            ┌─────────────────────────┼─────────────────────────┐
                            ▼                         ▼                         ▼
                   [ auth.py Blueprint ]    [ orders.py Blueprint ]    [ staff.py Blueprint ]
                   • Werkzeug Hashing       • AJAX Cart & Checkout     • Status Transitions
                   • Session Auth           • Concurrency Guard        • Revenue CSV Exports
                            └─────────────────────────┼─────────────────────────┘
                                                      ▼
                                        [ db.py + domain.py + MySQL ]
                                        (Parameterized SQL · schema.sql)

    Order State Pipeline:  PLACED ──► ACCEPTED ──► PREPARING ──► READY FOR PICKUP ──► COLLECTED

---

## Key Engineering Highlights

### Student Ordering Portal
- **Categorized Pure Veg Menu & Instant Search:** Fast filtering across Snacks, Main Course, Beverages, and Desserts with high-definition dish lightbox previews, prep times, and ratings.
- **Zero-Reload AJAX Cart & Dual-Theme UI:** Asynchronous item quantity controls (`+` / `-`), floating cart summary, promo code handling, Dark/Light theme switching, and instant toast notifications without full page reloads.
- **Kitchen Throughput Protection:** Enforces a **2-order concurrency cap** per student to prevent spam orders during peak recess hours, paired with a dynamic **Rush-O-Meter** wait-time estimator and **Food Roulette** picker.

### Kitchen & Staff Operations (`/staff/dashboard`)
- **Stateful Fulfillment Pipeline:** Real-time transitions across `PLACED`, `ACCEPTED`, `PREPARING`, `READY FOR PICKUP`, and `COLLECTED`.
- **Live Inventory Toggles:** One-click stock availability controls to immediately hide sold-out dishes from the student menu.
- **Financial Reconciliation & Analytics:** Daily revenue tracking, top-selling dish breakdowns, and automated **CSV financial report exports** for end-of-day accounting.

### Public TV Counter Display & Voice Announcer (`/queue`)
- **Split-Screen Token Board:** Separates in-preparation orders from ready-for-pickup tokens for high-visibility counter displays.
- **Automated Voice Announcements:** Browser-native **Web Speech API (TTS)** triggers an audio chime and spoken token announcement the moment an order enters `READY`.
- **Low-Lag State Sync:** Backed by MySQL autocommit handling (`db.py`) and cache-busting JSON polling for consistent state across student, staff, and TV screens.

### Backend & Data Integrity Decisions
- **SQL Injection Prevention:** Enforces parameterized SQL queries across `db.py` and all Flask Blueprints.
- **Atomic Daily Order Tokens:** Resets pickup token sequences at `1` each day using a composite unique constraint on `(order_date, token_number)` to prevent duplicate token collisions under concurrent checkouts.
- **Historical Price Integrity:** Snapshots `unit_price` inside `order_items` at checkout so future menu price edits never corrupt past receipts or CSV revenue reconciliation reports.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.10+, Flask (Modular Blueprints), Werkzeug Password Hashing |
| **Database** | MySQL Server, PyMySQL, Relational Schema (`schema.sql`) |
| **Frontend** | HTML5, Custom Dual-Theme CSS3 Design System, ES6 JavaScript (AJAX), Web Speech API |
| **Testing & Config** | `tests/` Test Suite, Environment-Based Configuration (`.env.example`) |

---

## Repository Structure

    Team-CodeBite-CanteenFlow/
    ├── docs/                    # Platform UI screenshots (Dark/Light menu & auth views)
    ├── static/
    │   ├── css/style.css        # Unified dual-theme CanteenFlow brand CSS
    │   └── js/app.js            # AJAX cart, toasts, lightbox & queue polling
    ├── templates/
    │   ├── login.html           # Authentication login view
    │   ├── registeration.html   # Student registration view
    │   ├── menu.html            # Pure Veg menu & ordering portal
    │   ├── cart.html            # Cart review, promo code & token schedule
    │   ├── my_orders.html       # Active & past order history
    │   ├── order.html           # Live ticket status & receipt
    │   ├── queue.html           # Public TV display & TTS voice announcer
    │   ├── staff_dashboard.html # Kitchen order fulfillment pipeline
    │   ├── staff_menu.html      # Live menu stock controls
    │   └── staff_analytics.html # Revenue summaries & CSV exports
    ├── tests/                   # Automated verification tests
    ├── app.py                   # Flask application entry point
    ├── auth.py                  # Authentication & session Blueprint
    ├── orders.py                # Student ordering & AJAX Blueprint
    ├── staff.py                 # Staff operations & TV queue Blueprint
    ├── db.py                    # MySQL connection & autocommit handlers
    ├── domain.py                # Core business logic & concurrency rules
    ├── config.py                # Environment & database configuration
    ├── init_db.py               # Database initialization script
    ├── schema.sql               # Relational schema & sample seed data
    ├── requirements.txt         # Python dependencies
    ├── .env.example             # Environment variable template
    └── LICENSE                  # MIT License

---

## Quick Start (Local Setup)

1. **Clone the repository:**
   `git clone https://github.com/UtkarshDeore7/Team-CodeBite-CanteenFlow.git && cd Team-CodeBite-CanteenFlow`
2. **Create a virtual environment and install dependencies:**
   `python -m venv venv && pip install -r requirements.txt`
3. **Configure environment variables:**
   Copy `.env.example` to `.env` and fill in your local MySQL credentials and Flask secret key.
4. **Initialize the MySQL database:**
   Import `schema.sql` into MySQL (or run `python init_db.py`).
5. **Run the application:**
   `python app.py`

---

## License

Released under the [MIT License](./LICENSE).
