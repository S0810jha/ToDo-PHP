# ToDo PHP App

A simple To-Do list web app built with PHP and MySQL (designed for XAMPP).

## ✅ Features
- Add, check/uncheck, and remove tasks
- Uses PDO for database interaction

## 🔧 Requirements
- XAMPP (Apache + MySQL)
- PHP (with PDO MySQL extension)

## 🚀 Setup
1. Place project in your web server root (e.g., `C:\xampp\htdocs\ToDo`).
2. Start **Apache** and **MySQL** from the XAMPP control panel.
3. Create the database and table (use phpMyAdmin or MySQL CLI):

```sql
CREATE DATABASE IF NOT EXISTS todo_list;
USE todo_list;

CREATE TABLE IF NOT EXISTS `todos` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(255) NOT NULL,
  `checked` TINYINT(1) DEFAULT 0,
  `date_time` DATETIME DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

4. Confirm database credentials in `db_conn.php` (defaults assume XAMPP: user `root`, empty password).
5. Open the app in your browser: `http://localhost/ToDo/index.php`.

## 📁 Files
- `index.php` — Main UI for listing and adding tasks
- `add.php` — Handles adding a new task
- `check.php` — Toggles task checked/unchecked via AJAX
- `remove.php` — Deletes a task
- `db_conn.php` — Database connection using PDO
- `style.css` — Basic styling

## ⚠️ Troubleshooting
- If you see "Connection failed" messages, make sure MySQL is running and credentials in `db_conn.php` are correct.
- If tasks don't appear, ensure the `todos` table exists and has the schema above.

---

If you'd like, I can also add a SQL file (`schema.sql`) containing the create statements or a quick install script. 👍