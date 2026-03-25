<div align="center">

# 🛍️ KALKI O2D Offline v6

### Multi-Store Order & Operations Management System

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-2.x-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://mysql.com)
[![Google Sheets](https://img.shields.io/badge/Google_Sheets-API-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)](https://developers.google.com/sheets)

*A production-grade, offline-capable operations platform powering 12 KALKI Fashion retail stores across India.*

</div>

---

## 📌 Overview

**KALKI O2D Offline** is a comprehensive internal operations platform built for [KALKI Fashion](https://kalkifashion.com) — managing the full lifecycle of retail store operations including order management, CRM sync, inventory tracking, support ticketing, demand forecasting, and AI-powered analytics.

The system integrates seamlessly with Google Sheets, Favkart CRM, WebEngage, and Anthropic Claude AI — keeping 12 stores in sync with a centralised MySQL database.

---

## 🏪 Stores Covered

| Zone | Stores |
|------|--------|
| **West** | Santacruz, Ahmedabad, Surat, Kalaghoda |
| **North** | Delhi, Pitampura, Ludhiana, Chhatarpur, Indore |
| **South** | Hyderabad, Bangalore, Chennai |

---

## ✨ Features

### 🔐 Authentication & Access Control
- Secure login with bcrypt password hashing
- Email verification & password reset via SMTP
- Role-based access: **Admin · Manager · Staff · Viewer · CRM · CRM Manager**
- Persistent 30-day sessions with custom `kalki_o2d_session` cookies

### 📦 Order Management
- Full CRUD operations on orders across all 12 stores
- Multi-select filters by category, status, payment mode, division & date range
- Bulk order updates and batch status changes

### 🔄 Data Sync & Export
- **Auto-sync every 20 minutes** with Google Sheets (105-column export format)
- Daily scheduled exports: Omnichannel (4:00 AM IST), Sheet Console (6:00 AM IST)
- Bidirectional sync with Favkart CRM and WebEngage
- Store-level locking to prevent concurrent sync conflicts

### 📊 Analytics & Pivot Tables
- Dynamic pivot tables for SPOC status, product categories, and order analytics
- Make-to-order (MTO) pivot analytics
- Support performance metrics dashboard

### 🤖 AI-Powered Features
- **Demand Forecasting** using Facebook Prophet with seasonal calendar event integration
- **AI Report Generation** powered by Anthropic Claude API

### 🎫 Support Ticketing
- Help desk with file attachments (up to 10MB per file)
- Ticket tracking, replies, and resolution analytics

### 📞 FMS Leads & CRM
- Full lead lifecycle management with 44+ tracking fields
- Appointment scheduling, follow-ups, outcomes, and call recording URLs
- Inbound/outbound call tracker with call center metrics

### 📈 More Modules
- Payment pending tracker
- Design number catalog management
- Rack & inventory management
- User activity & session logging
- Real-time notification system

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Backend** | Python 3.12, Flask |
| **Database** | MySQL 8.0 (32-connection pool) |
| **Scheduling** | APScheduler |
| **Sheets / Drive** | Google Sheets API v4, Google Drive API |
| **CRM** | Favkart CRM API, WebEngage API |
| **AI / ML** | Anthropic Claude API, Facebook Prophet, pandas |
| **Auth** | bcrypt, Flask Sessions, SMTP (Gmail) |
| **Deployment** | IIS (web.config), python-dotenv |

---

## 📁 Project Structure

```
O2D_Offline_v6/
│
├── app.py                        # Main Flask app & scheduler setup
├── auth_routes.py                # Login, register, roles
├── overview_routes.py            # Order listing & filters
├── order_management_routes.py    # Order CRUD
├── order_update.py               # Bulk order updates
│
├── export_console_routes.py      # Google Sheets export & auto-sync
├── sync_and_bulk_routes.py       # Multi-channel sync (WebEngage, Favkart)
├── omnichannel_console_routes.py # Omnichannel daily sync
├── sheet_console_routes.py       # Sheet console daily sync
│
├── crm_sync.py                   # Google Sheets CRM sync
├── favkart_crm_sync.py           # Favkart CRM integration
├── fms_leads_routes.py           # Lead management (44 fields)
│
├── pivot.py / mto_pivot.py / new_pivot.py   # Analytics & pivot tables
├── forecast.py                   # Prophet demand forecasting
├── ai_report_routes.py           # AI report generation
│
├── support_routes.py             # Help desk ticketing
├── support_analytics_routes.py   # Support metrics
├── payment_pending_routes.py     # Payment tracking
├── notification_routes.py        # Notifications
├── user_activity_routes.py       # Session & activity logs
├── settings_routes.py            # App configuration
│
├── templates/                    # Jinja2 HTML templates
├── json/                         # Config JSON files
└── .gitignore
```

---

## ⚙️ Setup & Installation

### Prerequisites
- Python 3.12+
- MySQL 8.0+
- Google Cloud project with Sheets & Drive APIs enabled

### 1. Clone the repository
```bash
git clone https://github.com/aayushm-beep/O2D_Offline_v6.git
cd O2D_Offline_v6
```

### 2. Install dependencies
```bash
pip install flask mysql-connector-python google-auth google-api-python-client \
            bcrypt python-dotenv apscheduler requests pytz pandas prophet anthropic
```

### 3. Configure environment variables
Create a `.env` file in the root directory:
```env
DB_HOST=localhost
DB_USER=your_mysql_user
DB_PASSWORD=your_mysql_password
DB_NAME=kalki_o2d_offline

FLASK_SECRET_KEY=your_secret_key

GMAIL_USER=your@gmail.com
GMAIL_APP_PASSWORD=your_app_password

ANTHROPIC_API_KEY=your_anthropic_key
WEBENGAGE_LICENSE_CODE=your_license
WEBENGAGE_API_KEY=your_key
FAVKART_API_KEY=your_key
```

### 4. Add Google credentials
Place your Google Service Account JSON file as `credentials.json` in the root directory.

### 5. Run the application
```bash
python app.py
```

The app will be available at `http://localhost:5000`

---

## 🔒 Security Notes

> **Important:** The following files contain sensitive credentials and are excluded from version control via `.gitignore`. **Never commit these files.**

- `.env` — Database & API credentials
- `credentials.json` — Google Service Account key
- `daily_exports/` — Large CSV export files

---

## 👥 User Roles

| Role | Access Level |
|------|-------------|
| **Admin** | Full system access |
| **Manager** | Console, orders, reporting |
| **Staff** | Store-level order entry & updates |
| **Viewer** | Read-only access |
| **CRM** | CRM module access |
| **CRM Manager** | CRM team management |

---

## 📄 License

This is a proprietary internal tool developed for **KALKI Fashion**.
All rights reserved © 2026 KALKI Fashion.

---

<div align="center">
  <sub>Built with ❤️ for KALKI Fashion Operations Team</sub>
</div>
