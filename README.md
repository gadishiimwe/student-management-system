# Student Management System

A PHP and MySQL web application for managing student records and school notices. The project includes separate administration and student areas, along with the SQL schema and bundled frontend assets.

## Technologies
- PHP with PDO and the PDO MySQL extension
- SQL (MySQL)
- HTML
- CSS
- JavaScript
- MySQL

## Features
- Manage students and classes from the administration area
- Create and manage homework, notices, and public notices
- Let students view homework and notices and submit homework
- Search records and generate date-based reports
- Student and administrator profile and password-management pages

## Requirements
- Apache with PHP
- MySQL
- PHP PDO and PDO MySQL extensions

XAMPP, WAMP, or an equivalent local PHP/MySQL stack can provide these services.

## Installation
1. Copy the `studentms/` directory into your web server's document root.
2. Create a MySQL database named `studentmsdb`.
3. Import [`SQL File/studentmsdb.sql`](SQL%20File/studentmsdb.sql) into that database.
4. Configure the database host, username, password, and database name in:
   - `studentms/includes/dbconnection.php`
   - `studentms/admin/includes/dbconnection.php`
   - `studentms/user/includes/dbconnection.php`
5. Open `http://localhost/studentms/` in a browser.

Use local development credentials in the configuration files. Do not commit production database credentials or real user data.