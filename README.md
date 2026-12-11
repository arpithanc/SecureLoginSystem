# Secure Login System

A secure user authentication web application developed using Python Flask.

## Project Overview

The Secure Login System allows users to register, log in, access a protected dashboard, and securely log out.

## Features

- User Registration
- User Login and Authentication
- Password Hashing using Flask-Bcrypt
- Input Validation
- SQL Injection Protection using SQLAlchemy queries
- Session Management
- CSRF Protection
- Protected Dashboard
- Secure Logout

## Technologies Used

- Python
- Flask
- Flask-Bcrypt
- Flask-SQLAlchemy
- Flask-WTF
- SQLite
- HTML

## Project Structure

```text
SecureLoginSystem/
│
├── templates/
│   ├── register.html
│   ├── login.html
│   └── dashboard.html
│
├── app.py
├── database.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/arpithanc/SecureLoginSystem.git
```

2. Open the project folder:

```bash
cd SecureLoginSystem
```

3. Install dependencies:

```bash
py -m pip install -r requirements.txt
```

4. Create a local `.env` file containing a strong SECRET_KEY.

5. Run the application:

```bash
py app.py
```

6. Open your browser:

```text
http://127.0.0.1:5000
```

## Security Features

- Passwords are stored as bcrypt hashes.
- Input validation helps reject invalid user data.
- SQLAlchemy parameterized queries help protect against SQL injection.
- Flask sessions manage authenticated users.
- CSRF protection helps prevent cross-site request forgery.

## Author

**Arpitha N C**

Information Science and Engineering

## License

This project is created for educational purposes.
