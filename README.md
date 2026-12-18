# PassBuddy – Outpass Management System

**PassBuddy** is a full-stack web application designed to digitize and streamline the student outpass request and approval process for educational institutions and hostels. Built with **Python**, **Flask**, and **MongoDB**, it replaces manual paper-based permissions with an automated, transparent, and easy-to-track digital workflow.

---

## Features

- **User Authentication:** Secure registration and login system with role-based access for students and administrators/wardens.
- **Outpass Request Submission:** Simple, user-friendly form for students to apply for outpasses by specifying reasons, destinations, and departure/return schedules.
- **Approval Workflows:** Dedicated admin dashboard allowing authorities to review, approve, or reject outpass requests efficiently.
- **Real-Time Status Tracking:** Students can track the live status of their applications (`Pending`, `Approved`, `Rejected`) and view past outpass logs.
- **Database Integration:** Powered by MongoDB for scalable, schema-flexible storage of user accounts and outpass records.

---

## Tech Stack

- **Backend:** Python, Flask
- **Database:** MongoDB
- **Frontend:** HTML5, CSS3, JavaScript, Jinja2

---

## Installation & Setup

### Prerequisites
- Python 3.8+
- MongoDB (Local instance or MongoDB Atlas URI)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com
   cd passbuddy
   ```

2. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   Create a `.env` file in the root directory and add your configuration:
   ```env
   SECRET_KEY=your_secret_key_here
   MONGO_URI=mongodb://localhost:27017/passbuddy
   ```

5. **Run the application**
   ```bash
   python app.py
   ```
   Open your browser and navigate to `http://127.0.0.1:5000`.

---

## Project Structure

```text
passbuddy/
├── app.py               # Main Flask application & routes
├── requirements.txt     # Python dependencies
├── .env                 # Environment variables (not tracked in Git)
├── static/              # CSS, JS, and image assets
└── templates/           # HTML templates
```

---


