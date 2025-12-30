<p align="center"> <a href="https://laravel.com" target="_blank"> <img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400"> </a> </p> <p align="center"> <img src="https://img.shields.io/badge/Laravel-REST%20API-red" alt="Laravel REST API"> <img src="https://img.shields.io/badge/Frontend-JavaScript-yellow" alt="JavaScript"> <img src="https://img.shields.io/badge/CRUD-User%20Management-blue" alt="CRUD"> <img src="https://img.shields.io/badge/License-MIT-green" alt="License"> </p>
About This Project

This project is a User Management System built using Laravel REST API and a Vue.js frontend.
It demonstrates how to perform complete CRUD (Create, Read, Update, Delete) operations using API-based architecture.

The goal of this project is to practice and showcase:

RESTful API development

Frontend–backend communication using Fetch API

Proper CORS configuration

Clean and structured Laravel routing

GitHub-ready project setup

Features

Create new users

View all users

View a single user for editing

Update user details

Delete users

API-based architecture

CORS enabled for frontend access

Clean .gitignore and secure environment handling

API Endpoints

GET /api/users/all – Fetch all users

GET /api/users/{id} – Fetch single user

POST /api/users/create – Create user

PUT /api/users/update/{id} – Update user

DELETE /api/users/delete/{id} – Delete user

Learning This Project

This project is ideal if you want to learn:

Laravel API routes

Using fetch() with Laravel APIs

Handling CORS issues

Updating forms dynamically

Basic frontend–backend integration

Git and GitHub best practices

Laravel’s official documentation is available at
👉 https://laravel.com/docs

Installation

Clone the repository

git clone https://github.com/YOUR_USERNAME/user-management-system.git


Install dependencies

composer install
npm install


Environment setup

cp .env.example .env
php artisan key:generate


Configure database in .env

Run migrations

php artisan migrate


Start server

php artisan serve

CORS Configuration

CORS is enabled to allow frontend requests.

php artisan vendor:publish --tag="cors"
php artisan config:clear


Ensure config/cors.php allows all origins during development.

Contributing

This project is primarily for learning and demonstration.
Feel free to fork and improve it for your own use.

Code of Conduct

Please maintain respectful and professional behavior when using or extending this project.

Security Vulnerabilities

If you find a security issue, please report it responsibly.
Do not expose sensitive environment files.

License

This project is open-sourced software licensed under the
MIT License.