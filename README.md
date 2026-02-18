 Vehicle Service Management System

A web-based Vehicle Service Management System designed to streamline the process of handling vehicle service requests and management operations.

This project demonstrates full-stack development concepts including backend logic, database integration, CRUD operations, and admin panel design.

📑 Table of Contents

[📖 Overview](#-overview)
[✨ Features](#-features)
[🛠️ Tech Stack](#️-tech-stack)
[📂 Project Structure](#-project-structure)
[⚙️ Installation](#️-installation)
[🚀 Usage](#-usage)
[🎯 Learning Outcomes](#-learning-outcomes)
[🔮 Future Improvements](#-future-improvements)
[📸 Screenshots](#-screenshots)
[📄 License](#-license)

📖 Overview

Vehicle Service Management System is a web application that allows users to submit vehicle service requests while providing administrators with a centralized dashboard to manage services, mechanics, inventory, and reports.

The project was built as a practical learning application to understand how real-world service management systems work.

 Features

 👤 User Module

* Submit service requests
* View service details
* Simple user interface

 🔐 Admin Module

* Admin login system
* Service & category management
* Mechanic management
* Service request tracking
* Inventory management
* Reports and records handling

 🛠️ Tech Stack

| Technology | Usage               |
| ---------- | ------------------- |
| HTML       | Structure           |
| CSS        | Styling             |
| JavaScript | Interactivity       |
| Bootstrap  | UI Design           |
| PHP        | Backend Development |
| MySQL      | Database            |


📂 Project Structure


vehicle-service-management/
│
├── index.php
├── home.php
├── about.php
├── send_request.php
├── view_service.php
├── config.php
├── initialize.php
│
├── admin/
│   ├── login.php
│   ├── home.php
│   ├── maintenance/
│   ├── mechanics/
│   ├── service_requests/
│   ├── inventory/
│   ├── report/
│   └── user/
│
├── assets/
├── classes/
├── database/
├── uploads/
└── plugins/

⚙️ Installation

1️⃣ Clone the Repository

bash
git clone https://github.com/your-username/vehicle-service-management.git

 
 2️⃣ Move Project Folder

Place the project inside:

htdocs (XAMPP)
or
www (WAMP)

3️⃣ Setup Database

Open phpMyAdmin
Create a new database
Import the SQL file from the `/database` folder

 4️⃣ Configure Database

Update `config.php`:

php
$db_host = "localhost";
$db_user = "root";
$db_pass = "";
$db_name = "vehicle_service";

 Usage

1. Start Apache and MySQL (XAMPP/WAMP)
2. Open browser and visit:


http://localhost/vehicle-service-management


3. Access admin panel via:

http://localhost/vehicle-service-management/admin

 Learning Outcomes

* Full-stack web development basics
* PHP backend structure
* Database integration using MySQL
* CRUD operations implementation
* Admin dashboard workflow
* Project folder organization

 Future Improvements

* User authentication system
* Email notifications
* Better UI/UX design
* REST API integration
* Performance improvements


 Screenshots

> Add screenshots here after uploading for better presentation.

Example:


![Homepage](screenshots/home.png)


 📄 License

This project is created for educational and learning purposes.
