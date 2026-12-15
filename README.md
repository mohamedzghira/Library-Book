# Library Management System

A web application for running a library's daily work, built with PHP and MySQL. Staff manage books, categories, members and loans from one dashboard, and available copies are updated as books are borrowed and returned.

## Features

- **Dashboard:** totals for books, loans and members
- **Books:** add, view, edit and delete books, with author, publisher, year, language, category and number of copies
- **Categories:** organize books by subject
- **Loans:** record borrowing, due and return dates
- **Copy tracking:** refuses a loan when no copies are left, and adjusts the count on loan and return
- **Members:** manage member accounts
- **Employees:** manage staff accounts (shown in the admin menu only)
- **Member page:** members see the books they currently have on loan

### User roles

| Role | Intended access |
| --- | --- |
| Admin | All modules, including employees |
| Employee | Books, categories, loans and members |
| Member | Their own borrowed books |

## Tech stack

- PHP with MySQLi
- MySQL / MariaDB
- Bootstrap 5, jQuery and AJAX

## Getting started

Requirements: [XAMPP](https://www.apachefriends.org) or another Apache, PHP and MySQL setup.

1. Clone the repository.
2. Copy the `CODE` folder into your web root (`htdocs` in XAMPP) and rename it to **`lib_sys`**. The name matters because the application's links use `/lib_sys/`.
3. Start Apache and MySQL.
4. In phpMyAdmin, create a database named `db_lib` and import `lib_sys/db_lib.sql`.
5. If your database login is not `root` with an empty password, update `lib_sys/db_connct.php`.
6. Open http://localhost/lib_sys/.

### Demo accounts

The SQL file includes these sample accounts for local use only.

| Role | Email | Password |
| --- | --- | --- |
| Employee | `ahmed@example.com` | `password1` |
| Member | `sarah@example.com` | `password2` |

The sample admin uses `admin` as both email and password. The login form's email field may not accept `admin`, so change it to a valid address in the `users` table first.

## Project structure

```text
├── CODE/
│   ├── book_management/
│   ├── borrowing_management/
│   ├── categories_management/
│   ├── employee_management/
│   ├── members_management/
│   ├── Member_page/          # Member view
│   ├── assets/               # CSS, JavaScript and images
│   ├── db_connct.php         # Database connection
│   ├── db_lib.sql            # Schema and sample data
│   └── index.php             # Login page
├── SRS/                      # Requirements specification
└── SDD/                      # Design document
```

## Known limitations

This is a learning project and is not ready for production:

- Passwords are stored as plain text and should use `password_hash()`.
- Some queries insert form values directly into SQL and should use prepared statements.
- Pages check that a user is signed in but not their role, and several data and action scripts have no login check.
- The member page query mixes `Books` and `books`, which fails on case-sensitive MySQL servers such as those on Linux.

## Background

Developed as a team project for the ITSE412 course (Fall 2024) at the College of Information Technology, University of Tripoli.

## Credits

Interface based on the [NiceAdmin](https://bootstrapmade.com/nice-admin-bootstrap-admin-html-template/) template by BootstrapMade, used under the [BootstrapMade license](https://bootstrapmade.com/license/).
