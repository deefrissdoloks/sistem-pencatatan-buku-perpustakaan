<div align="center">

<img src="assets/header.svg" alt="Library Book Management System" width="100%" />

**A Laravel-based web application for managing library books and borrowing activities.**

[![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-UI-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

[Overview](#-overview) · [Features](#-key-features) · [Architecture](#-application-architecture) · [Installation](#-getting-started)

[GitHub Repository](https://github.com/deefrissdoloks/sistem-pencatatan-buku-perpustakaan) · [Developer Portfolio](https://deefrissdoloks.github.io/defris-dolokaribu-portfolio/)

</div>

---

## 📚 Overview

**Library Book Management System** is a web application developed to support day-to-day library administration. It brings book catalog management and borrowing records into one application, helping users maintain organized and accessible library data.

The project was built as an academic web development project using the Laravel framework. It applies the Model–View–Controller (MVC) pattern and includes authentication, database-backed book management, borrowing workflows, and supporting features such as PDF generation and email notifications.

## 🎯 Project Objectives

- Digitize book catalog and borrowing records.
- Provide a centralized interface for managing library information.
- Support book availability and stock tracking.
- Organize borrowing transactions and their statuses.
- Apply Laravel MVC, database operations, authentication, and validation in a practical application.

## ✨ Key Features

| Module | Capabilities |
|---|---|
| **Authentication** | Login, registration, logout, email verification, forgot/reset password, and password confirmation. |
| **Book Management** | Create, view, update, delete, and search book records; manage stock; export book data to PDF. |
| **Borrowing Management** | Record borrowing transactions, manage borrower and book information, and review borrowing status. |
| **Scanner** | Scanner page provided as part of the borrowing workflow. |
| **Email Notification** | Send email notifications related to borrowing activities. |
| **User Profile** | Update profile information, change password, and delete an account. |
| **Dashboard** | Provide a library information dashboard. |

## 🧰 Technology Stack

| Technology | Role |
|---|---|
| [Laravel 12](https://laravel.com/) | Main PHP web application framework |
| [PHP 8.2+](https://www.php.net/) | Backend programming language |
| [MySQL](https://www.mysql.com/) | Relational database |
| Blade | Server-side view templating |
| [Tailwind CSS](https://tailwindcss.com/) | UI styling |
| [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) | Client-side interactions |
| [Vite](https://vite.dev/) | Frontend asset development and build tooling |
| [Composer](https://getcomposer.org/) | PHP dependency management |
| [npm](https://www.npmjs.com/) | JavaScript dependency management |
| Laravel Sanctum | API token and authentication support included in the project dependencies |
| Laravel DomPDF | PDF document generation |
| Simple QrCode | QR code generation |

## 🏗️ Application Architecture

The application follows Laravel's MVC structure. A typical request is routed to the relevant controller, which interacts with Eloquent models and the database before returning a Blade view.

```mermaid
flowchart TD
    U[User / Browser] --> R[Laravel Routes]
    R --> C[Controllers]
    C --> M[Eloquent Models]
    M --> DB[(MySQL Database)]
    C --> V[Blade Views]
    V --> U
    C --> S[Supporting Services]
    S --> PDF[PDF Generation]
    S --> MAIL[Email Notifications]
    S --> QR[QR Code / Scanner Workflow]
```

### Main application modules

```text
app/
├── Http/
│   └── Controllers/
├── Mail/
├── Models/
└── Providers/

database/
├── migrations/
├── factories/
└── seeders/

resources/
├── css/
├── js/
└── views/
    ├── auth/
    ├── books/
    ├── borrowings/
    ├── components/
    ├── emails/
    ├── layouts/
    └── profile/

routes/
├── web.php
└── auth.php
```

The structure above highlights the main areas relevant to the application's features. Other Laravel framework directories and configuration files are omitted for readability.

## 🔄 Core Workflows

### Book management

1. An authorized user opens the book management page.
2. The user views or searches the available book records.
3. The user adds, edits, or removes a book record.
4. The application stores the changes in the database.
5. Book information can be exported as a PDF document.

### Borrowing management

1. The user accesses the borrowing module.
2. Borrower and book information are entered or selected.
3. The borrowing transaction is recorded.
4. The transaction status can be managed through the application.
5. Email notification functionality supports communication related to borrowing.

## ⚙️ Getting Started

Follow these steps to run the project locally.

### Prerequisites

Make sure the following tools are installed:

- PHP 8.2 or later
- Composer
- MySQL
- Node.js and npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/deefrissdoloks/sistem-pencatatan-buku-perpustakaan.git
cd sistem-pencatatan-buku-perpustakaan
```

### 2. Install dependencies

```bash
composer install
npm install
```

### 3. Configure the environment

Create your local environment file:

```bash
cp .env.example .env
```

On Windows Command Prompt, use:

```bat
copy .env.example .env
```

Generate the Laravel application key:

```bash
php artisan key:generate
```

### 4. Configure the database

Create a MySQL database, for example `perpustakaan`, then update the database settings in your `.env` file:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=perpustakaan
DB_USERNAME=root
DB_PASSWORD=
```

Use the database credentials configured on your own machine. Do not commit your `.env` file or real credentials.

### 5. Run database migrations

```bash
php artisan migrate
```

If the project seeders are intended to be used in your environment, you can run:

```bash
php artisan migrate --seed
```

### 6. Build frontend assets

For development:

```bash
npm run dev
```

For a production asset build:

```bash
npm run build
```

### 7. Start the Laravel development server

Open a separate terminal if Vite is running:

```bash
php artisan serve
```

Visit the application at:

```text
http://127.0.0.1:8000
```

## 🧪 Testing

The repository includes PHPUnit/Laravel testing support. Run the test suite with:

```bash
php artisan test
```

> Test results depend on the local environment and test configuration. Run the command to verify the current project state.

## 🔐 Configuration & Security Notes

- Keep environment-specific values in `.env`.
- Do not commit database passwords, mail credentials, application secrets, or other private configuration.
- The repository's ignore rules exclude local environment and dependency/build directories such as `.env`, `vendor`, and `node_modules`.
- Configure mail settings in `.env` before testing email notifications.
- Use a local development database when testing migrations.

## 📌 Project Status

**Academic Project · Laravel Web Application**

This repository documents the source code and implementation of a library book and borrowing management application. The README describes the features documented for the project; deployment and production readiness should be evaluated separately.

## 🚀 Possible Future Improvements

- Add more detailed borrowing and return history.
- Expand reporting and filtering by date or transaction status.
- Improve dashboard summaries and library statistics.
- Add deployment documentation and production environment guidance.
- Add application screenshots and a demonstration workflow.

## 👨‍💻 Developer

**Defris Doloksaribu**  
D3 Computer Technology · Institut Teknologi Del

- GitHub: [@deefrissdoloks](https://github.com/deefrissdoloks)
- Portfolio: [defris-dolokaribu-portfolio](https://deefrissdoloks.github.io/defris-dolokaribu-portfolio/)

---

<div align="center">

**Built with Laravel · Documented for learning and collaboration**

If you find this project useful, feel free to explore the source code or share feedback.

</div>
