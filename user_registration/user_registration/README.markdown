# User Registration System Using PHP and MySQL

## Overview
This project is a web-based user registration and authentication system built with PHP, MySQL, HTML, CSS, and JavaScript. It allows users to register an account, log in securely, access a protected dashboard, and log out. The system emphasizes security (password hashing, prepared statements) and responsive design with a modern gradient UI (#74ebd5 to #9face6).

## Features
- **User Registration**: Form with client- and server-side validation (email, password length, matching).
- **Secure Login**: Authenticates users with hashed passwords and MySQL prepared statements.
- **Protected Dashboard**: Displays personalized welcome message for logged-in users.
- **Session Management**: Handles user sessions with secure logout functionality.
- **Responsive UI**: Mobile-friendly design with animations (fadeIn, popIn).
- **Security**: Prevents SQL injection, XSS, and stores hashed passwords.

## Project File Structure
```
user-registration-system/
├── index.html          # Registration form with JS validation
├── login.php           # Login form and authentication logic
├── register.php        # Processes registration, stores user data
├── success.php         # Registration success confirmation page
├── dashboard.php       # Protected user dashboard
├── logout.php         # Destroys session and redirects to login
├── style.css          # Global styles (gradient, responsive design)
└── user_registration.sql # MySQL schema for users table
```

### File Descriptions
- **index.html**: Entry point with a registration form collecting full name, email, username, and password. Includes JavaScript to validate password matching before submission to register.php.
- **login.php**: Displays a login form and processes credentials using MySQL prepared statements. Verifies passwords with `password_verify` and sets session variables on success.
- **register.php**: Validates registration form inputs (email format, password length ≥6, matching), hashes passwords, and inserts data into the `users` table using prepared statements.
- **success.php**: Shows a confirmation message with a login button after successful registration, styled with animations for a polished user experience.
- **dashboard.php**: A protected page accessible only to logged-in users, displaying a welcome message with the username (sanitized via `htmlspecialchars`) and a logout link.
- **logout.php**: Clears session data using `session_unset` and `session_destroy`, then redirects to login.php for secure session termination.
- **style.css**: Defines a consistent, responsive UI with a gradient background (#74ebd5 to #9face6), hover effects, and mobile-friendly media queries.
- **user_registration.sql**: SQL script to create the `user_registration` database and `users` table (id, full_name, email, username, password).

## Prerequisites
- **XAMPP**: Local server with Apache and MySQL (or similar, e.g., WAMP, MAMP).
- **PHP**: Version 7.4 or higher for `password_hash` and MySQLi support.
- **MySQL**: For database storage and management.
- **Web Browser**: Chrome, Firefox, or any modern browser for testing.

## Setup Instructions
1. **Install XAMPP**: Download and install XAMPP from [apachefriends.org](https://www.apachefriends.org).
2. **Start Servers**: Launch Apache and MySQL via the XAMPP control panel.
3. **Create Database**:
   - Open phpMyAdmin (`http://localhost/phpmyadmin`).
   - Create a database named `user_registration`.
   - Import `user_registration.sql` to set up the `users` table.
4. **Deploy Project**:
   - Copy the project folder to `C:\xampp\htdocs\user-registration-system` (Windows) or equivalent path.
   - Ensure all files (index.html, login.php, etc.) are in the folder.
5. **Access the Application**:
   - Open a browser and navigate to `http://localhost/user-registration-system/index.html`.
6. **Test the System**:
   - Register a new user via index.html.
   - Log in via login.php.
   - Access the dashboard and log out to verify functionality.

## Database Schema
```sql
CREATE DATABASE user_registration;
USE user_registration;
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    username VARCHAR(50) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL
);
```

## Security Features
- **Password Hashing**: Uses `password_hash` and `password_verify` for secure password storage.
- **SQL Injection Prevention**: Employs MySQL prepared statements.
- **XSS Protection**: Sanitizes outputs with `htmlspecialchars`.
- **Input Validation**: Checks email format, password length, and matching.
- **Session Security**: Regenerates sessions on login; clears on logout.

## Usage
1. Navigate to `index.html` to register a new user.
2. After successful registration, you’re redirected to `success.php`.
3. Log in via `login.php` to access the `dashboard.php`.
4. Use the logout link on the dashboard to end the session.

## Future Enhancements
- Add email verification for new users.
- Implement password reset functionality.
- Support role-based access (e.g., admin, user).
- Integrate social login (e.g., Google, Facebook).
- Add user profile management features.

## Troubleshooting
- **Database Connection Error**: Ensure MySQL is running in XAMPP and database credentials match (host: localhost, user: root, password: empty, dbname: user_registration).
- **Page Not Found**: Verify files are in the correct `htdocs` folder and URL is correct.
- **Form Errors**: Check PHP error logs in XAMPP for debugging.

## Contributing
Contributions are welcome! Fork the repository, make changes, and submit a pull request with a description of your updates.

## License
This project is licensed under the MIT License.