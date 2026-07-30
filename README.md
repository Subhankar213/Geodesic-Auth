# 🌍 Geodesic Auth

A secure graphical authentication system where users authenticate by clicking an **ordered sequence of locations on an interactive world map** instead of entering a traditional text password.

Unlike conventional password systems, Geodesic Auth converts a sequence of geographical coordinates into a secure cryptographic hash using **PBKDF2-HMAC-SHA256**. The original coordinates are never stored in the database, making the system resistant to database leaks.

---

## 📖 Project Overview

Geodesic Auth is a Flask-based authentication system that demonstrates an alternative authentication mechanism using map coordinates.

During registration, users choose **3 to 6 locations** on the map in a specific order.

During login, they must click approximately the same locations in the correct order to authenticate.

To improve usability, every click is automatically snapped to a predefined grid before hashing, allowing users to click "close enough" rather than the exact same pixel.

---

## ✨ Features

- 🌍 Interactive world map authentication
- 📍 Coordinate-based graphical password
- 🔢 Ordered click sequence authentication
- 🔒 PBKDF2-HMAC-SHA256 password hashing
- 🧂 Random salt generation for every user
- 📦 SQLite database storage
- 🎯 Grid-based tolerance for easier re-authentication
- 🚫 Raw coordinates are never stored
- 🛡 Protection against brute-force attacks
- ⏳ Temporary account lock after repeated failed logins
- 🎭 Decoy markers during login to reduce shoulder surfing attacks
- 📊 Live entropy calculator showing password strength
- 📱 Responsive modern UI built with HTML, CSS and JavaScript

---

## 🛠 Tech Stack

### Backend
- Python
- Flask
- SQLite
- hashlib
- hmac

### Frontend
- HTML5
- CSS3
- JavaScript
- Leaflet.js
- CARTO Dark Map Tiles

---

## 📂 Project Structure

```
Geodesic-Auth/
│
├── app.py                 # Flask backend
├── geodesic_auth.db       # SQLite database
├── requirements.txt
│
├── templates/
│   └── index.html
│
├── static/
│   ├── style.css
│   └── app.js
│
└── README.md
```

---

## ⚙ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Subhankar213/geodesic-auth.git

cd geodesic-auth
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Flask application

```bash
python app.py
```

### 4. Open your browser

```
http://localhost:5000
```

---

## 🚀 How It Works

### Registration

1. Enter a username.
2. Select **3–6 locations** on the map.
3. Click **Register**.
4. The coordinates are:
   - snapped to a tolerance grid
   - converted into an ordered sequence
   - hashed using PBKDF2-HMAC-SHA256 with a random salt
5. Only the hash and salt are stored.

---

### Login

1. Enter the same username.
2. Click approximately the same locations in the same order.
3. The generated hash is compared with the stored hash.
4. Authentication succeeds only if both hashes match.

---

## 🔐 Security Features

- PBKDF2-HMAC-SHA256 password hashing
- Unique random salt for every user
- Raw coordinates are never stored
- Constant-time hash comparison
- Username enumeration protection
- Brute-force rate limiting
- Temporary account lockout
- Ordered sequence authentication
- Grid-based click tolerance
- Decoy markers against shoulder surfing

---

## 📊 Entropy Visualization

The application includes a real-time entropy calculator that estimates:

- Effective keyspace
- Entropy in bits
- Equivalent alphanumeric password length

This helps users understand the strength of their graphical password.


```
screenshots/

├── register.png
├── login.png
├── dashboard.png
```

---

## 📌 Future Improvements

- Email verification
- Multi-factor authentication
- Password recovery mechanism
- User dashboard
- HTTPS deployment
- PostgreSQL support
- Docker containerization
- JWT authentication
- Cloud deployment
- Mobile responsive improvements

---

## 👨‍💻 Author

**Subhankar Matia**

B.Tech Computer Science & Engineering

---

## 📜 License

This project is intended for educational and research purposes.

MIT License
