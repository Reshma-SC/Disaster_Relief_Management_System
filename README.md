# 🌍 Disaster Relief Management System

A Django-powered platform to streamline disaster relief efforts by connecting organisers and donors. It enables organisers to post verified disaster cases and receive secure manual donations, while donors can contribute transparently and track their impact.

## 🚀 Features

- Role-based registration for organisers and donors
- Secure login with custom password validation
- Organiser dashboard with sidebar navigation and disaster summaries
- Donor dashboard with donation history and feedback options
- Manual bank transfer donation flow with transaction ID validation
- Messaging system for organiser-donor communication
- Feedback and reporting tools for transparency

## 🛠️ Tech Stack

- **Backend**: Django, SQLite/PostgreSQL
- **Frontend**: HTML, CSS, Bootstrap
- **Authentication**: Django custom user model
- **Payment Flow**: Manual bank transfer with validation
- **Third-party Integration**: Razorpay (optional for future phases)

## 📦 Installation

```bash
git clone https://github.com/yourusername/disaster-relief.git
cd disaster-relief
python -m venv env
source env/bin/activate  # or env\Scripts\activate on Windows
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
