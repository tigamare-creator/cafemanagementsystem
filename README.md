# Location Cafe Management System

A professional cafe management system built with Java, Spring Boot, MySQL, HTML, CSS, and JavaScript.

## Features
- Admin login system
- Dashboard with sales, orders, and item summary
- Menu management (add, edit, delete)
- Order system with cart, quantity controls, and checkout
- Billing receipt generation and print support
- Order history stored in MySQL

## Setup
1. Create a MySQL database named `cafedb`.
2. Update `src/main/resources/application.properties` with your MySQL username and password.
3. Run the app with Maven:
   ```bash
   mvn spring-boot:run
   ```
4. Open `http://localhost:8080` in your browser.

## Admin Login
- Username: `admin`
- Password: `coffee123`

## Notes
- The app uses a coffee house style palette with warm brown and milky white tones.
- Menu and order data persist through MySQL using JPA.
