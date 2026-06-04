# ATM Simulator System

## Overview

The ATM Simulator System is a Java-based desktop banking application developed using Java Swing and MySQL.
This project simulates the working of an Automated Teller Machine (ATM) and provides banking functionalities such as account creation, login authentication, deposit, withdrawal, fast cash, balance enquiry, mini statement generation, and PIN change.

The project follows a modular architecture and uses JDBC for database connectivity.

---
<img width="861" height="608" alt="image" src="https://github.com/user-attachments/assets/048e69dd-67a2-4862-ba12-ce78163cc5e5" />



.

# Features

* User Registration (Multi-step Signup Form)
* Secure Login Authentication
* Deposit Money
* Withdraw Money
* Fast Cash Withdrawal
* Balance Enquiry
* Mini Statement
* PIN Change
* MySQL Database Integration
* GUI-based ATM Interface

---

# Technologies Used

| Technology  | Purpose                   |
| ----------- | ------------------------- |
| Java        | Core Programming Language |
| Java Swing  | GUI Development           |
| JDBC        | Database Connectivity     |
| MySQL       | Database Management       |
| Eclipse IDE | Development Environment   |

---

# Project Structure

```bash
ATM-Simulator-System/
│
├── src/
│   └── ASimulatorSystem/
│       ├── Login.java
│       ├── Signup.java
│       ├── Signup2.java
│       ├── Signup3.java
│       ├── Transactions.java
│       ├── Deposit.java
│       ├── Withdrawl.java
│       ├── FastCash.java
│       ├── BalanceEquiry.java
│       ├── MiniStatement.java
│       ├── Pin.java
│       ├── Conn.java
│       └── Practice.java
│
├── icons/
├── build/
└── README.md
```

---

# Modules Developed

## 1. Login Module

Authenticates users using Card Number and PIN.

## 2. Signup Module

Allows new users to create a bank account using multi-page registration forms.

## 3. Deposit Module

Enables users to deposit money into their account.

## 4. Withdrawal Module

Allows users to withdraw money after balance verification.

## 5. Fast Cash Module

Provides quick withdrawal options like Rs.100, Rs.500, Rs.1000, etc.

## 6. Balance Enquiry Module

Displays the current account balance.

## 7. Mini Statement Module

Shows recent transaction history.

## 8. PIN Change Module

Allows users to securely update their ATM PIN.

---

# Database Tables

## signup

Stores personal details of users.

## signup2

Stores additional account information.

## signup3

Stores account type and banking services.

## login

Stores card number and PIN.

## bank

Stores all transaction records.

---

# System Architecture

```text
User Interface (Java Swing)
          ↓
Business Logic (Java Classes)
          ↓
JDBC Connectivity
          ↓
MySQL Database
```

---

# Flow of the System

1. User opens ATM application
2. User logs in or signs up
3. Credentials are validated
4. ATM menu is displayed
5. User selects banking operations
6. Data is stored/retrieved from MySQL database
7. Result is displayed on screen

---

<img width="897" height="649" alt="image" src="https://github.com/user-attachments/assets/452138ec-a806-4a17-9757-17cccd58c7cd" />

# How to Run the Project

## Step 1: Clone Repository

```bash
git clone https://github.com/your-username/ATM-Simulator-System.git
```

## Step 2: Open Project

Open the project in Eclipse IDE or IntelliJ IDEA.

## Step 3: Configure MySQL

Create a database:

```sql
CREATE DATABASE bankmanagementsystem;
```

Import required tables into MySQL.

## Step 4: Update Database Credentials

In `Conn.java`:

```java
c = DriverManager.getConnection(
    "jdbc:mysql:///bankmanagementsystem",
    "root",
    "your_password"
);
```

## Step 5: Run Project

Run `Login.java` file.

---

# Future Enhancements

* OTP Verification
* Transaction History Export
* Online Fund Transfer
* QR Code Payments
* Email/SMS Notifications
* Admin Dashboard

---

# Screenshots

* Login Page
* Signup Form
* ATM Main Menu
* Deposit Screen
* Withdrawal Screen
* Mini Statement

---

# References

1. Oracle Java Documentation – https://docs.oracle.com/javase/
2. MySQL Documentation – https://dev.mysql.com/doc/
3. JDBC API Documentation – https://docs.oracle.com/javase/tutorial/jdbc/
4. Java Swing Documentation – https://docs.oracle.com/javase/tutorial/uiswing/

---

# Author

**Jyothi BK**
Information Science and Engineering
AIT Chikkamagaluru

---
