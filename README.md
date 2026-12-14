<h1 align="center">🛍️ Nexora — Full-Stack E-Commerce Platform</h1>

<p align="center">
  <strong>Live Demo:</strong> <a href="https://nexora-india.vercel.app/">nexora-india.vercel.app</a> &nbsp;|&nbsp;
  <strong>Repository:</strong> <a href="https://github.com/saikrishna416/nexora">github.com/saikrishna416/nexora</a>
</p>

Nexora is a responsive, full-stack e-commerce web application built with **React (Vite)** and **Django**. Designed for an intuitive online shopping experience, it supports multi-category product browsing, variant-based pricing, cart and wishlist management, Razorpay online payments, order tracking, verified customer reviews, and a complete admin dashboard.

---

# 🔑 Admin Demo Credentials (For Testing)

To test the admin dashboard (managing products, categories, inventory variants, customer orders, and support tickets) on the [Live Website](https://nexora-india.vercel.app/):

* **Username:** `nexora_admin`
* **Password:** `admin@123`

*(Note: Customers can also create a new account directly via Sign Up and test checkout safely using Razorpay Test Mode or Cash on Delivery.)*

---

# 📸 Application Screenshots

<img width="2720" height="1530" alt="Nexora Application Screenshots" src="https://github.com/user-attachments/assets/5e2031cf-2c32-42d3-8768-02fce8a18419" />

1. **Customer Homepage:** Product discovery, search bar, and curated category navigation.
2. **Checkout & Payment:** Integrated Razorpay payment gateway supporting Cards, NetBanking, Wallets, and UPI.
3. **Admin Dashboard:** Store operations overview with live metrics for orders, revenue, products, returns, support tickets, and users.

---

# ✨ Key Features
🛍️ Nexora — Full-Stack E-Commerce Platform

Live Demo: nexora-india.vercel.app  

Repository: github.com/saikrishna416/nexora

---
🧰 Tech Stack

Layer	Technologies

Frontend	React.js, Vite, JavaScript (ES6+), HTML5, CSS3
Backend	Python, Django, Django REST APIs
Database & Media	PostgreSQL / SQLite, Cloudinary (Product & Review Media)
Payments	Razorpay Payment Gateway
Deployment	Vercel (Frontend), Render (Backend)
---
📂 Project Structure

```text
nexora/
├── frontend/               # React + Vite client application
│   ├── public/             # Static assets
│   ├── src/                # Components, pages, context, and API services
│   ├── index.html          # Entry HTML template
│   ├── vite.config.js      # Vite bundler configuration
│   └── vercel.json         # Vercel routing rules
│
└── backend/                # Django REST backend
    ├── accounts/           # User authentication & profile management
    ├── products/           # Product catalog, categories & variants
    ├── cart/               # Shopping cart logic
    ├── wishlist/           # Saved items management
    ├── orders/             # Checkout, order tracking & returns
    ├── payments/           # Razorpay order creation & verification
    ├── reviews/            # Verified product ratings & photo reviews
    ├── core/               # Shared utilities & support tickets
    ├── config/             # Django project settings & URL routing
    └── manage.py           # Django CLI entry point
```
---
🚀 Local Setup Guide
1. Clone the Repository
```bash
git clone https://github.com/saikrishna416/nexora.git
cd nexora
```
2. Backend Setup (Django)
```bash
cd backend
python -m venv venv
# Activate virtual environment:
# Windows: venv\Scripts\activate | Mac/Linux: source venv/bin/activate

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
3. Frontend Setup (React + Vite)
Open a new terminal window:
```bash
cd frontend
npm install
npm run dev
```
---
👤 Author

Talupuri Venkata Sai Krishna

GitHub: @saikrishna416

LinkedIn: Venkata Sai Krishna Talupuri
