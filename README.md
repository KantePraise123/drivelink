# Full-Stack Django & React Application

A complete web application built with a Python Django backend and a React JavaScript frontend.

## 📁 Project Structure

```text
├── backend/          # Django API source code
│   ├── manage.py
│   └── requirements.txt
├── frontend/         # React SPA source code
│   ├── package.json
│   └── src/
└── README.md
```

---

## 🚀 Getting Started

Follow these steps to set up and run both the backend and frontend services locally.

### ⚙️ Backend Setup (Django)

Navigate to the `backend` directory to configure the database and install your Python packages.

1. **Navigate to backend folder:**
   ```bash
   cd backend
   ```
2. **Create a virtual environment:**
   ```bash
   python -m venv venv
   ```
3. **Activate the virtual environment:**
   * **Windows:** `venv\Scripts\activate`
   * **macOS/Linux:** `source venv/bin/activate`
4. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
5. **Apply database migrations:**
   ```bash
   python manage.py migrate
   ```
6. **Start the Django server:**
   ```bash
   python manage.py runserver
   ```
   *The backend API will run at:* `http://127.0.0`

---

### 💻 Frontend Setup (React)

Open a separate terminal window to install Node modules and spin up the user interface.

1. **Navigate to frontend folder:**
   ```bash
   cd frontend
   ```
2. **Install Node dependencies:**
   ```bash
   npm install
   ```
3. **Start the development server:**
   ```bash
   npm start
   ```
   *(Note: If using Vite, run `npm run dev` instead).*
   *The frontend application will run at:* `http://localhost:3000/`

---

## 🛠️ Required Technologies

Ensure you have these core tools installed before beginning setup:

* **Python 3.x**
* **Node.js & npm**
