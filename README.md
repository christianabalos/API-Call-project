<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>
# API Call Project

## Full Name

Christian Abalos

## Project Title

Student API CRUD using Laravel

## Project Description

This project is a Laravel-based REST API that performs CRUD (Create, Read, Update, and Delete) operations for student records. The API supports HTTP methods such as GET, POST, PUT, PATCH, and DELETE. Postman was used to test and demonstrate all API endpoints.

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/christianabalos/API-Call-project.git
```

### 2. Open the Project Folder

```bash
cd API-Call-project
```

### 3. Install Dependencies

```bash
composer install
npm install
```

### 4. Configure Environment File

Copy the example environment file:

```bash
cp .env.example .env
```

Update the database configuration in `.env`.

### 5. Create Database

Create a MySQL database named:

```sql
CREATE DATABASE api_call;
```

### 6. Run Migrations

```bash
php artisan migrate
```

### 7. Start the Laravel Server

```bash
php artisan serve
```

### 8. Test API Endpoints Using Postman

Available Endpoints:

* GET `/api/students`
* GET `/api/students/{id}`
* POST `/api/students`
* PUT `/api/students/{id}`
* PATCH `/api/students/{id}`
* DELETE `/api/students/{id}`

## Screen Recording Demonstration

Google Drive Link:

https://drive.google.com/drive/folders/1yDdT52U-j-h9zfk9qStbF4xBeoS14tTc?usp=drive_link

## GitHub Repository

Repository Link:

https://github.com/christianabalos/API-Call-project

