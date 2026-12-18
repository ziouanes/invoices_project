# Invoices Management System

A Laravel 7 web application for managing invoices, organized by sections (banks or departments) and products. It tracks payment status, keeps a history of each invoice, stores attachments, produces reports and controls access with roles and permissions. The interface is in Arabic and uses a right-to-left admin dashboard template.

## Features

- Authentication (login and registration) with Laravel UI; the home page redirects signed-in users to the dashboard
- Sections and products management (each product belongs to a section)
- Invoices: create, edit, delete, with invoice number, invoice and due dates, section, product, collection amount, commission, discount, VAT rate and value, total and notes
- Products list loaded dynamically for the selected section
- Payment status workflow: unpaid, paid and partially paid, with payment date; every status change is recorded in the invoice details history
- Lists of paid, unpaid and partially paid invoices
- File attachments per invoice, stored in `public/Attachments/<invoice number>`, with view, download and delete
- Archive: invoices can be archived (soft delete), restored or permanently deleted
- Printable invoice page
- Export of all invoices to Excel
- Invoice report (by status and date range, or by invoice number) and customer report (by section, product and date range)
- Users management and roles/permissions with spatie/laravel-permission; each menu item and action is protected by a permission
- Database notification sent to users when an invoice is created

## Tech Stack

- PHP ^7.2.5
- Laravel 7, laravel/ui 2.4
- spatie/laravel-permission ^3.18
- maatwebsite/excel ^3.1
- laravelcollective/html ^6.2
- MySQL
- Blade templates with a Bootstrap-based admin template, Laravel Mix

## Project Structure

```
app/
  Http/Controllers/    Invoices, InvoicesDetails, InvoiceAttachments, InvoiceAchive (archive),
                       Sections, Products, Invoices_Report, Customers_report, User, Role, Admin
  Exports/InvoicesExport.php
  Notifications/       Invoice notifications
  invoices.php, invoices_details.php, invoice_attachments.php, sections.php, products.php
database/
  migrations/          Sections, invoices, products, invoice details, attachments, permissions, notifications
  seeds/               PermissionTableSeeder, CreateAdminUserSeeder
resources/views/
  invoices/            List, add, edit, details, status update, paid/unpaid/partial, archive, print
  reports/             Invoice and customer reports
  users/, roles/       User and role management
routes/web.php
```

## Getting Started

### Prerequisites

- PHP 7.2.5 or newer and Composer
- MySQL
- Node.js and npm (only to rebuild front-end assets)

### Installation

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Set your database credentials in `.env`, then create the tables and seed the permissions:

```bash
php artisan migrate
php artisan db:seed --class=PermissionTableSeeder
```

`CreateAdminUserSeeder` creates an `owner` role with all permissions and assigns it to a first user. Set your own name, email and password in `database/seeds/CreateAdminUserSeeder.php`, then run:

```bash
php artisan db:seed --class=CreateAdminUserSeeder
php artisan serve
```

## Usage

| Route | Description |
| --- | --- |
| `/` | Login page (redirects to `/home` when signed in) |
| `/home` | Dashboard |
| `/sections`, `/products` | Sections and products |
| `/invoices` | Invoice list, add and edit |
| `/InvoicesDetails/{id}` | Invoice details, history and attachments |
| `/Status_show/{id}` | Change payment status |
| `/Invoice_Paid`, `/Invoice_UnPaid`, `/Invoice_Partial` | Invoices by status |
| `/Archive` | Archived invoices |
| `/Print_invoice/{id}` | Printable invoice |
| `/export_invoices` | Download invoices as Excel |
| `/invoices_report`, `/customers_report` | Reports |
| `/users`, `/roles` | Users and roles (authenticated) |
