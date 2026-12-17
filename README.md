# Event Management System

A web-based Event Management System developed using **PHP and MySQL**. This project provides a platform where users can explore event packages, book events, view galleries, and submit feedback. Admins can manage packages, bookings, gallery images, and customer feedback through a separate admin panel.

## 🚀 Features

### 👨‍💼 Admin Panel
- Admin Login and Logout
- Add, Edit, View and Delete Event Packages
- Manage Gallery Images
- View Customer Bookings
- Update Booking Status
- View Customer Feedback

### 👤 User Panel
- User Registration and Login
- Browse Available Event Packages
- View Package Details and Prices
- Book Event Packages
- View My Bookings
- View Event Gallery
- Submit Feedback
- User Logout

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Webpage Structure |
| CSS | Website Styling |
| JavaScript | Frontend Functionality |
| PHP | Backend Development |
| MySQL | Database Management |
| XAMPP | Local Server |
| phpMyAdmin | Database Administration |

## 📁 Project Structure

```text
Event-Management-System/
│
├── admin/                  # Admin panel
├── uploads/                # Event and gallery images
├── user/                   # User panel
│
├── .gitignore              # Git ignored files
├── LICENSE                 # Project License
├── README.md               # Project Documentation
├── db.php                  # Database Connection
├── event_managment_db.sql  # MySQL Database
└── index.php                # Main Homepage
```

## ⚙️ Installation and Setup

### 1. Install XAMPP

Download and install [XAMPP](https://www.apachefriends.org/).

### 2. Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/siddharth11102008/Event-Management-System.git
```

### 3. Move Project to XAMPP

Copy the cloned project folder into:

```text
C:\xampp\htdocs\
```

### 4. Start XAMPP Services

Open XAMPP Control Panel and start:

- Apache
- MySQL

### 5. Create and Import Database

1. Open `http://localhost/phpmyadmin/`.
2. Create a database named `event_managment_db`.
3. Select the newly created database.
4. Click the **Import** tab.
5. Choose `event_managment_db.sql`.
6. Click **Import** or **Go**.

### 6. Configure Database Connection

Open `db.php` and check the database connection settings:

```php
<?php
$conn = mysqli_connect("localhost", "root", "", "event_managment_db");

if (!$conn) {
    die("Connection Failed: " . mysqli_connect_error());
}
?>
```

Update the username, password, or database name if your local MySQL configuration is different.

### 7. Run the Project

Open your browser and visit:

```text
http://localhost/Event-Management-System/
```

## 🎯 Project Objective

The objective of this project is to develop a user-friendly web application that simplifies event package management and customer booking processes. It provides separate interfaces for administrators and users to manage event-related activities efficiently.

## 👨‍💻 Developer

**Siddharth Solanki**

Diploma in Computer Engineering

GitHub: [siddharth11102008](https://github.com/siddharth11102008)

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

⭐ If you find this project useful, consider giving it a star on GitHub!
