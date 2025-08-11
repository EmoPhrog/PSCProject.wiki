# Cardex Wiki

## Overview
**Cardex** is a premium car rental web application that allows users to browse vehicles, sign up, log in, change prices between multiple currencies, and make payments online.  
It is designed to be user-friendly, responsive, and visually appealing.

---

## Features
- 🔐 **User Authentication** – Sign Up and Sign In system using PHP & MySQL.
- 🚗 **Car Rental System** – View available cars and request rentals.
- 💱 **Currency Switcher** – Supports MYR (Malaysia), IDR (Indonesia), and SGD (Singapore) with real-time price conversion.
- 💳 **Payment Gateway UI** – Accepts Visa & Mastercard with icons displayed.
- 🔍 **Search Bar with Icon** – Quickly find vehicles.
- 📱 **Responsive Design** – Works on desktop and mobile devices.

---

## Pages
| Page | Description |
|------|-------------|
| `index.html` | Homepage with car listings and search bar. |
| `login.php` | Login page with password toggle and PHP authentication. |
| `register.php` | Registration page with confirm password field. |
| `payment.html` | Payment page with credit card icons. |
| `dashboard.php` | User dashboard after login. |

---

## Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/username/cardex.git
   cd cardex
   ```
2. Open `index.html` in your browser.
3. Sign up or log in before renting a car.
4. Use the currency dropdown (with flags) to switch between MYR, IDR, and SGD.
5. Proceed to payment using Visa or Mastercard.

---

## Setup & Installation (Localhost with PHP)
If you want to use the **Sign In / Sign Up** features, you must run the project on a PHP server.

### Requirements
- [XAMPP](https://www.apachefriends.org/index.html) or [MAMP](https://www.mamp.info/en/downloads/)
- PHP 7.4 or above
- MySQL Database
- A web browser

### Steps
1. **Install XAMPP or MAMP**  
   Download and install one of the tools above.

2. **Move the Project to Server Folder**  
   - For XAMPP: Move the `cardex` folder to `htdocs`.  
     Example:  
     ```
     C:\xampp\htdocs\cardex
     ```
   - For MAMP: Move the `cardex` folder to `htdocs` inside the MAMP directory.

3. **Start Server**
   - Open XAMPP or MAMP.
   - Start **Apache** and **MySQL**.

4. **Create Database**
   - Go to:
     ```
     http://localhost/phpmyadmin
     ```
   - Click **New** and name the database:
     ```
     cardex_db
     ```
   - Click **SQL** and paste this schema:
     ```sql
     CREATE TABLE users (
       id INT AUTO_INCREMENT PRIMARY KEY,
       username VARCHAR(50) NOT NULL UNIQUE,
       email VARCHAR(100) NOT NULL UNIQUE,
       password VARCHAR(255) NOT NULL,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
     );
     ```

5. **Access the Site**
   - Open:
     ```
     http://localhost/cardex
     ```

6. **Login Credentials**
   For demo purposes, you can insert a test user:
   ```sql
   INSERT INTO users (username, email, password)
   VALUES ('admin', 'admin@example.com', MD5('1234'));
   ```

7. **Updating Database Connection**
   - In `login.php` and `register.php`, set:
     ```php
     $conn = mysqli_connect("localhost", "root", "", "cardex_db");
     ```

---

## Currency Conversion
| Currency | Conversion from MYR |
|----------|----------------------|
| MYR      | 1:1                  |
| IDR      | 1:3500               |
| SGD      | 1:0.29               |

> 💡 Adjust these rates in `currency.js`.

---

## Future Plans
- Add booking history.
- Enable live exchange rate API.
- Add PayPal support.
- Multi-language support.
