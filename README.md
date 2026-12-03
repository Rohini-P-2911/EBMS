# Electricity Bill Management System (EBMS)

Full-stack project: HTML, CSS, JavaScript, Java 17, Spring Boot 3.2.5 and MySQL.

## Run locally
1. Install JDK 17+, Maven and MySQL.
2. Create a MySQL user or edit `src/main/resources/application.properties` with your username and password. The `ebms` database and tables are created automatically.
3. From this project folder run `mvn spring-boot:run`.
4. Open http://localhost:8080.

## Login
- Admin: `admin` / `admin123` (created automatically on first run).
- Admin creates customer accounts under Customer management. Each customer receives a unique ID such as `EB1001`.
- Customers use the username and password created by the admin. Customers see only their own bills and analysis.

## Features
- Separate admin and customer views, login/logout, customer IDs.
- Admin creates customers, sets monthly usage limits, enters previous/current meter readings and generates bills.
- Customers view bills and pay from their account using the demo UPI/Card/Net Banking selector.
- Payment creates a transaction reference and printable browser history. Demo only: no real payment gateway or money movement is connected.
- Duplicate payment is blocked and reports `ALREADY PAID`.
- Monthly history and analysis can be filtered for all available years from 2020 to the current year.
- Alerts are shown when monthly usage exceeds the customer's configured limit.
- Responsive red-and-white interface with separate navigation pages.

## Tariff (preserved from supplied README)
- 200 units or below = ₹0.
- Above 200 units: first 100 free, 101-200 ₹2.25, 201-400 ₹4.50, 401-500 ₹6, 501+ ₹8 per unit.
- The tariff is implemented in `Api.tariff()`.

## Notes
- This is a local academic/demo project. The payment flow is simulated; integrate a payment gateway and production-grade authentication before deployment.
- Customer ID generation is intended for a single-admin local project. For a public production system, use a database sequence/transaction-safe ID generator and add role-based security hardening.
