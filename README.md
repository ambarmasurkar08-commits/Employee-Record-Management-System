# Employee Record Management System

<p align="center">
  <img src="erms/front/images/hiring.gif" alt="Employee Record Management System" width="700">
</p>

<p align="center">
  A PHP and MySQL based web application for managing employee records,
  profiles, education, and work experience — with separate panels for
  employees and administrators.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white" alt="Bootstrap">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript">
</p>

---

## 📸 Screenshots

<p align="center">
  <img src="erms/front/images/event.jpg" alt="Events" width="420">
  <img src="erms/front/images/personal.jpg" alt="Employee Profile" width="420">
</p>

<p align="center">
  <img src="erms/front/images/property.jpg" alt="Services" width="420">
  <img src="erms/front/images/static.jpg" alt="Dashboard" width="420">
</p>

## ✨ Features

### Employee Panel
- Register and log in securely
- View and update personal profile
- Add and edit education details
- Add and edit work experience
- Change password and recover forgotten password

### Admin Panel
- Admin login and dashboard
- View all registered employees
- View and edit any employee's profile
- Edit employee education and experience records
- Change admin password

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| PHP | Backend logic |
| MySQL | Database |
| HTML / CSS | Page structure and styling |
| JavaScript / jQuery | Interactivity |
| Bootstrap (SB Admin 2) | Responsive UI design |
| Font Awesome | Icons |

## 📁 Project Structure

```
Employee-Record-Management-System/
├── erms/                  # Main application folder
│   ├── admin/             # Admin panel
│   ├── front/             # Public website pages
│   ├── includes/          # Database connection, header, footer, sidebar
│   ├── css/               # Stylesheets
│   ├── js/                # JavaScript files
│   ├── img/               # Images
│   └── vendor/            # Bootstrap, jQuery, Font Awesome
├── SQL File/
│   └── ermsdb.sql         # Database file
└── readme.txt
```

## 🚀 How to Run This Project

1. Download or clone this repository:
   ```bash
   git clone https://github.com/ambarmasurkar08-commits/Employee-Record-Management-System.git
   ```
2. Copy the `erms` folder into your web server root directory:
   - **XAMPP:** `xampp/htdocs`
   - **WAMP:** `wamp/www`
   - **LAMP:** `var/www/html`
3. Start **Apache** and **MySQL** from your server control panel.
4. Open phpMyAdmin: http://localhost/phpmyadmin
5. Create a new database named **`ermsdb`**.
6. Import the `ermsdb.sql` file from the `SQL File` folder.
7. Open the project in your browser: http://localhost/erms
8. Register a new employee account, or log in to the admin panel at http://localhost/erms/admin

## 👤 Author

**Ambar**

- GitHub: [@ambarmasurkar08-commits](https://github.com/ambarmasurkar08-commits)
