# Event Management System

A web-based Event Management System developed using PHP and MySQL. This project helps users explore event packages, book events, view galleries, and submit feedback. It also provides an admin panel to manage packages, bookings, galleries, and customer feedback.

## 🚀 Features

### 👨‍💼 Admin Panel
- Admin Login and Logout
- Add and Manage Event Packages
- Edit and Delete Packages
- Add and Manage Gallery Images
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

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** PHP
- **Database:** MySQL
- **Local Server:** XAMPP
- **Database Management:** phpMyAdmin

## 📁 Project Structure

```text
Event-Management-System/
│
├── admin/
│   ├── add_gallery.php
│   ├── add_package.php
│   ├── edit_package.php
│   ├── delete_gallery.php
│   ├── delete_package.php
│   ├── view_booking.php
│   ├── view_feedback.php
│   ├── view_gallery.php
│   ├── view_package.php
│   └── index.php
│
├── user/
│   ├── register.php
│   ├── login.php
│   ├── index.php
│   ├── view_package.php
│   ├── package_details.php
│   ├── book_package.php
│   ├── my_booking.php
│   ├── view_gallery.php
│   └── feedback.php
│
├── uploads/
│   └── Event Images
│
├── database/
│   └── event_managment_db.sql
│
├── db.php
├── index.php
└── README.md
```

## ⚙️ Installation and Setup

### 1. Install XAMPP

Download and install XAMPP on your computer.

### 2. Clone the Repository

Open the terminal and execute:

```bash
git clone https://github.com/siddharth11102008/Event-Management-System.git
```

### 3. Move Project to XAMPP

Copy the project folder into:

```text
C:\xampp\htdocs\
```

### 4. Start XAMPP

Start the following services:
- Apache
- MySQL

### 5. Create Database

1. Open `http://localhost/phpmyadmin/`.
2. Create a database named `event_managment_db`.
3. Select the database.
4. Import the provided SQL file.

### 6. Configure Database Connection

Open `db.php` and configure your MySQL connection:

```php
<?php
$conn = mysqli_connect("localhost", "root", "", "event_managment_db");

if (!$conn) {
    die("Connection Failed: " . mysqli_connect_error());
}
?>
```

### 7. Run the Project

Open your browser and visit:

```text
http://localhost/Event-Management-System/
```

## 🎯 Project Objective

The main objective of this project is to develop a simple and user-friendly platform for managing event packages, customer bookings, event galleries, and feedback through separate admin and user panels.

## 👨‍💻 Developer

**Siddharth Solanki**

Diploma in Computer Engineering

GitHub: [siddharth11102008](https://github.com/siddharth11102008)

---

⭐ If you find this project useful, consider giving it a star!
