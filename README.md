# Laravel Business Manager Template

A clean Laravel template to manage clients, products, and invoices with authentication and a dynamic dashboard. Perfect for beginners or students who want a ready-to-use base project.

## Features
- Authentication (Login / Register)
- Clients CRUD
- Products CRUD
- Invoices CRUD
- Dynamic Dashboard
- Monthly Income Chart
- Tailwind CSS UI

## Tech Stack
- Laravel
- MySQL
- Blade
- Tailwind CSS
- Chart.js

## Requirements
- XAMPP / WAMP / Laragon (Local Server)
- PHP 8+
- Composer
- Node.js & npm (for building assets)

## Installation
Clone the project and install dependencies:
```bash
git clone https://github.com/amineamor254/business-manager-laravel.git
cd business-manager-laravel
composer install
npm install && npm run build
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan db:seed
php artisan serve
