# EcoFinds Setup Guide

This document provides instructions for setting up the EcoFinds sustainable clothing e-commerce platform on your local machine.

## Prerequisites

- Python 3.x
- Node.js and npm
- Git

## Backend Setup

1. **Create a virtual environment**:
   ```bash
   python -m venv venv
   ```

2. **Activate the virtual environment**:
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```

3. **Install backend dependencies**:
   ```bash
   cd backend
   pip install -r requirements.txt
   ```

4. **Create a .env file**:
   Create a file named `.env` in the `backend` directory with the following content:
   ```
   SECRET_KEY=your-secret-key
   DEBUG=True
   ALLOWED_HOSTS=localhost,127.0.0.1
   CORS_ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000,http://localhost:5173
   ```

5. **Run migrations**:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

6. **Start the backend server**:
   ```bash
   python manage.py runserver
   ```
   The backend server will be available at http://127.0.0.1:8000/

## Frontend Setup

1. **Install frontend dependencies**:
   ```bash
   cd frontend
   npm install
   ```

2. **Start the development server**:
   ```bash
   npm run dev
   ```
   The frontend will be available at http://localhost:5173/

## API Endpoints

### Authentication
- Register: `http://127.0.0.1:8000/api/user/register/`
- Login: `http://127.0.0.1:8000/api/user/login/`
- Profile: `http://127.0.0.1:8000/api/user/profile/`
- Change Password: `http://127.0.0.1:8000/api/user/changepassword/`
- Reset Password: `http://127.0.0.1:8000/api/user/send-reset-password-email/`
- Token Refresh: `http://127.0.0.1:8000/api/user/token/refresh/`

### Shop
- Products: `http://127.0.0.1:8000/api/shop/products/`
- Cart: `http://127.0.0.1:8000/api/shop/cart/`
- Address: `http://127.0.0.1:8000/api/shop/address/`

## Troubleshooting

### Missing pkg_resources
If you encounter an error about missing `pkg_resources`, install setuptools:
```bash
pip install setuptools
```

### Frontend Development Server
The frontend uses Vite instead of the traditional Create React App. Use `npm run dev` instead of `npm start` to start the development server.