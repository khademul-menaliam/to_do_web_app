# To‑Do Web App

The **To‑Do Web App** is a simple yet powerful task management application built with Laravel. It allows users to create, edit, delete, and mark tasks as completed. Designed for simplicity, it helps you stay organized and productive.

---

## Features

- **Task Management:** Create new tasks, update existing ones, delete tasks you no longer need, and mark tasks as complete.
- **Simple UI:** Clean and easy-to-navigate interface, suitable for all users.
- **Laravel Framework:** Built on Laravel for robustness, security, and scalability.
- **Database Support:** Works with MySQL or other supported databases.
- **Responsive Design:** Accessible on both desktop and mobile devices.

---

## Prerequisites

Before running this project, make sure you have the following installed on your system:

- **PHP 8.0 or higher**
- **Composer** (Dependency Manager for PHP)
- **Laravel Installer**
- **MySQL** or another supported database
- **Node.js and npm** (optional, for asset compilation)

---

## Installation Guide

Follow these steps to set up the project on your local machine:

1. **Clone the repository**  
   Open your terminal and run:
   ```bash
   git clone https://github.com/khademul-menaliam/to_do_web_app.git
   cd to_do_web_app
   ```

2. **Install PHP dependencies**  
   ```bash
   composer install
   ```

3. **Set up the environment file**  
   Copy the example `.env` file:
   ```bash
   cp .env.example .env
   ```

4. **Generate an application key**  
   ```bash
   php artisan key:generate
   ```

5. **Configure the database**  
   Open `.env` in a text editor and update the following lines with your database information:
   ```
   DB_DATABASE=your_database_name
   DB_USERNAME=your_database_user
   DB_PASSWORD=your_database_password
   ```

6. **Run database migrations**  
   ```bash
   php artisan migrate
   ```

7. **Serve the application**  
   ```bash
   php artisan serve
   ```
   The app will be available at: [http://localhost:8000](http://localhost:8000)

---

## Usage Instructions

- **Add Tasks:** Use the form on the homepage to add a new task.
- **Mark Complete:** Check off tasks when you finish them.
- **Edit Tasks:** Modify an existing task’s title or details.
- **Delete Tasks:** Remove tasks that you no longer need.

This application helps you keep track of your daily to-dos in a straightforward manner.

---

## Contributing

If you'd like to contribute:

1. Fork this repository.
2. Create a new branch (`git checkout -b feature/your-feature`).
3. Make your changes and commit them (`git commit -m "Add some feature"`).
4. Push to the branch (`git push origin feature/your-feature`).
5. Open a Pull Request.

---

## License

This project is licensed under the MIT License. You are free to use, modify, and distribute it as per the license terms.

---

## Author

Developed by **Khadimul Islam**  
GitHub: [khademul-menaliam](https://github.com/khademul-menaliam)
