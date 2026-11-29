# College Management System 🎓

A web application to manage the full administration of a college.

### What Does It Do?
- Student Details - Add, Edit, Delete, Search
- Teacher / Faculty Management
- Attendance Management - Daily attendance + Percentage
- Fees Management - Fees payment + Department wise filter
- Examination / Result Management - Grade (A+, A, B+, B, C, F), Pass / Fail
- Notice Management
- Admin Login with Secure Session

### Modules
- Admin Module
- Student Management Module
- Staff Management Module
- Department Management Module
- Course Management Module
- Attendance Management Module
- Examination Management Module
- Fees Management Module

### Tools Used
- PHP
- MySQL / phpMyAdmin
- HTML, CSS, JavaScript
- XAMPP

### Benefit
- Paperwork reduced by 90%
- Instant Result Filtering & Report
- Secure Access via Session Management

### How To Run?

**1. Install XAMPP**
Download and install XAMPP from https://www.apachefriends.org

**2. Move Project Folder**
Copy the project folder to:
C:\xampp\htdocs\college-management-system

**3. Start XAMPP**
Open XAMPP Control Panel and Start Apache and MySQL

**4. Create Database**
Open browser and go to:
localhost/phpmyadmin

Create a new database named:
college_db

**5. Import Database**
Click on Import > Choose File > Select database.sql from project folder > Click Go

**6. Check Database Connection**
Open config.php / db.php and check:
$con = mysqli_connect("localhost", "root", "", "college_db");

**7. Run Project**
Open browser and go to:
localhost/college-management-system

**Default Login:**
Username: admin
Password: admin123

