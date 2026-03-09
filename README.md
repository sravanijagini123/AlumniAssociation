# Alumni Association Portal

Welcome to the Alumni Association Portal project! This is a web-based application built to help alumni stay connected with each other, share updates, manage careers, create forums, and RSVP for upcoming events.

## Prerequisites

Before setting up the project, make sure you have the following installed on your machine:

1. **PHP**: Specifically a PHP runtime to serve and run the code.
2. **MySQL Database System**: E.g., via **XAMPP**, **WAMP**, or native MySQL installation.
3. **Database Client (Optional)**: E.g., phpMyAdmin to easily import the MySQL schema.

---

## 🏗 System Architecture

The project is built on a straightforward and traditional LAMP/XAMPP-like architectural foundation. 

### Technology Stack
- **Frontend Layer**: Built using HTML, Vanilla CSS, and JavaScript. Uses jQuery and Bootstrap in parts for responsive layout styling.
- **Backend Layer / Logic**: Built entirely in **PHP**.
- **Data Layer / Storage**: Relational Database Management System driven by **MySQL**, used to store users, admin data, events, careers, forums, gallery items, and success stories.

### Modules Interface
- **User Portal (`/`)**: A general front-facing view where alumni and users can create accounts, view upcoming events, communicate via forums, and see job listings and galleries.
- **Admin Portal (`/admin`)**: A restricted backend where administrators manage the site properties, parse metrics, create and alter user/alumni records, submit new career opportunities or event alerts, and curate content.

---

## 🛠 Project Structure & Workflow

The web application divides its functionality into simple distinct files to handle different pages. Some key files include:

### 1. Root Application
- `index.php`: The main entry point routing rendering based on parameters.
- `login.php` / `signup.php`: Allow for user authentication and onboarding.
- `alumni_list.php`, `careers.php`, `forum.php`, `gallery.php`, `view_event.php`: Modules controlling specific functional pages of the platform.

### 2. Admin Interface
- `/admin/index.php`: The backend control center entry point.
- `/admin/db_connect.php`: Connects your backend scripts securely to the MySQL database `alumni_db`.
- `/admin/manage_*.php`: Utility files for admins to perform explicit C.R.U.D commands on internal assets (events, user registrations, careers, forms, settings, etc).

### 3. Assets
- `/css/`, `/js/`, `/assets/`: Used to store styling logic, scripting, and media/image uploads.
- `/database/alumni_db.sql`: Crucial startup database dump containing the tables the project expects.

---

## 🚀 How to Run the Project

Follow these steps to successfully run the project locally on your machine.

### Step 1: Start your Database Server
Open up XAMPP or your preferred backend server environment and start the **MySQL** service (typically running on port `3306`).

### Step 2: Set up the Database
1. Open up your database interface (e.g., `http://localhost/phpmyadmin` in XAMPP).
2. Create a new empty database named **`alumni_db`**.
3. Import the exact SQL dump schema provided. You can do this by executing the contents of `database/alumni_db.sql` into the newly created database.

### Step 3: Start the Web Server
Open up your terminal/command prompt, navigate to the root directory of this project where `index.php` is located, and run the following built-in PHP server command:

```bash
php -S localhost:8000
```
> *(Note: Ensure `php.exe` is registered in your environment PATH variables. If you are using XAMPP, this may commonly be located at `C:\xampp\php\php.exe`)*

### Step 4: Open in your Browser
Once the server is running, navigate to the following uniform resource locators:
- **Public Website Path**: [http://localhost:8000](http://localhost:8000)
- **Administrator Dashboard**: [http://localhost:8000/admin](http://localhost:8000/admin)
