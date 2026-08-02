# Rakhsh Wear - Men's Clothing Store

A modern, high-performance E-Commerce platform built for men's fashion and apparel. Featuring a responsive Flutter web/mobile frontend, dynamic product filtering, persistent shopping cart synchronization, and a lightweight Flask RESTful API backend.

---

## Tech Stack & Technologies Used

### Frontend (Client-Side)
- **Framework**: 
   [Flutter](Dart SDK `^3.10.1`)
- **State Management**: 
   [`provider`] (Centralized reactive application state for cart & user sessions)
- **Typography & Icons**: 
  - [`google_fonts`](Custom modern typography)
  - [`font_awesome_flutter`] & `cupertino_icons`
- **Network & Storage**:
  - [`http`](REST API integration with Flask backend)
  - [`shared_preferences`] (Client-side persistent key-value storage)

---

### Backend (Server-Side)
- **Language**: Python3
- **Framework**: [Flask 3.0.2](Lightweight REST API framework)
- **CORS Handling**: `Flask-Cors 4.0.0` (Cross-Origin Resource Sharing for API security)
- **Database**: SQLite3
  - `users.db` (User credentials & backend cart state storage)
  - `products.db` (Product details, images, categories, and inventory)
- **Production Server**: `gunicorn 21.2.0` (WSGI HTTP server for production deployment)

---

## Key Features

- **📱 Multi-Platform Support**: Optimized for Web, Android, iOS, and Desktop platforms via Flutter.
- **🔐 User Authentication**: Secure login and signup API flows with SQLite persistence.
- **🛒 Dynamic Shopping Cart**: 
  - Real-time cart updates & quantity management.
  - Automatic synchronization between local storage and backend SQLite database upon login.
- **🏷️ Product Catalog & Filtering**: Interactive browsing with search, category filters, pricing, size/color selectors, and star ratings.
- **🌐 Responsive UI Design**: Sleek visual aesthetics tailored for a modern e-commerce user experience.

---

## 📁 Project Structure

```text
Ecommerce/
├── backend/                  # Python Flask Backend
│   ├── app.py                # Flask server application & API routes
│   ├── init_db.py            # Database initialization script
│   ├── seed_products_db.py   # Product catalog seeding script
│   ├── products.db           # SQLite database for products catalog
│   ├── users.db              # SQLite database for user accounts & cart data
│   └── requirements.txt      # Python dependencies
│
├── frontend/                 # Flutter Frontend Application
│   ├── lib/                  # Dart source code (screens, widgets, providers, models)
│   ├── assets/               # Local static images & assets
│   ├── web/                  # Web configuration & Vercel deployment setup
│   └── pubspec.yaml          # Flutter dependencies & metadata
```

---

## Getting Started

### Prerequisites
- [Flutter SDK] installed on your system
- [Python 3.8+] installed

---

## 🔌 API Endpoints Summary

| Method | Endpoint        | Description                               |
| :---   | :---            | :---                                      |
| `POST` | `/signup`       | Register a new user account               |
| `POST` | `/login`        | Authenticate existing user & return cart   |
| `POST` | `/update_cart`  | Synchronize updated cart items to database|
| `GET`  | `/products`     | Fetch all products catalog from SQLite db  |

---
## 📊 System Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User as User (Client Browser)
    participant UI as Flutter Frontend (Client)
    participant CartState as CartProvider State
    participant API as Flask REST API (app.py)
    participant DB as SQLite Database

    User->>UI: Browse Catalog / Select Size
    UI->>API: GET /products
    API->>DB: Query products.db
    DB-->>API: Return products JSON
    API-->>UI: 200 OK (Product List)
    
    User->>UI: Click "Add to Cart"
    UI->>CartState: addToCart(product, size)
    CartState-->>UI: Instant UI update (notifyListeners)
    
    opt Asynchronous Backend Sync
        CartState->>API: POST /update_cart {id, cart_data}
        API->>DB: UPDATE users SET cart_data in users.db
        DB-->>API: Success
        API-->>CartState: 200 OK Sync Complete
    end
```
<img width="2500" height="3200" alt="rakhsh_sequence_diagram" src="https://github.com/user-attachments/assets/116064f9-841b-4d7b-ae9d-f08441653ca5" />

---
