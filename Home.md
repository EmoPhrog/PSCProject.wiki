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
- 🛠 **Admin Page** – Admin login with username and password to manage car listings and site content.

---

## Pages
| Page | Description |
|------|-------------|
| `index.php` | Homepage with car listings and search bar. |
| `login.php` | Login page with password toggle and PHP authentication. |
| `register.php` | Registration page with confirm password field. |
| `payment.php` | Payment page with credit card icons. |
| `logout.php` | Log out account. |

---

## Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/username/cardex.git
   cd cardex
   ```
2. Open `index.php` in your browser.
3. Sign up or log in before renting a car.
4. Use the currency dropdown (with flags) to switch between MYR, IDR, and SGD.
5. Proceed to payment using Visa or Mastercard.

---

## Setup & Installation (Localhost with PHP)
If you want to use the **Sign In / Sign Up** features, you must run the project on a PHP server.

### Requirements
- [XAMPP](https://www.apachefriends.org/index.html)
- PHP 7.4 or above
- MySQL Database
- A web browser

### Steps
1. **Install XAMPP**  
   Download and install the tools above.

2. **Move the Project to Server Folder**  
   - Move the `PSCProject` folder to `htdocs`.  
     Example:  
     ```
     C:\xampp\htdocs\PSCProject
     ```

3. **Start Server**
   - Open XAMPP
   - Start **Apache**.
   - Start **MySQL**.

4. **Create Database**
   - Go to:
     ```
     http://localhost/phpmyadmin
     ```
   - Create **database**:
     ```
     Create user and payment_system database
     ```
   - Click **Import** and Press **Choose File**:
     ```
     Choose user.sql and payment_system.sql
     ```

5. **Access the Site**
   - Open:
     ```
     http://localhost/PSCProject
     ```

6. **Updating Database Connection**
   - In `login.php` and `register.php`, set:
     ```php
     $host = "localhost";
     $user = "root";
     $pass = "";
     $db   = "user";;
     ```
   - In `payment.php`, set:
     ```php
     $host = "localhost";
     $user = "root";
     $pass = "";
     $db   = "payment_system";;
     ```

---

## Currency Conversion
| Currency | Conversion from MYR |
|----------|----------------------|
| MYR      | 1:1                  |
| IDR      | 1:3500               |
| SGD      | 1:0.29               |

> 💡 Adjust these rates in `script.js`.

---

## Future Plans
- Add booking history.
- Enable live exchange rate API.
- Add PayPal support.
- Multi-language support.
