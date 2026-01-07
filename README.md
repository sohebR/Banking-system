text
# 🏦 Banking Management System (Java + JDBC + MySQL)

![Java](https://img.shields.io/badge/Java-17%2B-blue)
![Gradle](https://img.shields.io/badge/Build-Gradle-02303A)
![Database](https://img.shields.io/badge/Database-MySQL-4479A1)
![JDBC](https://img.shields.io/badge/Data%20Access-JDBC-orange)
![Security](https://img.shields.io/badge/Security-ARGON2-success)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

A **professional-grade CLI Banking System** built with Java, JDBC, and MySQL — designed with clean architecture (DAO + Service layers), secure authentication, and transaction-safe money operations.

---

## ✨ Highlights

- 🔐 User registration & login (secure password hashing with **ARGON2**)
- 🧾 Account management (Savings / Checking / Business)
- 💸 Deposit / Withdraw / Transfer
- 🧠 ACID-safe transactions (banking operations are atomic)
- 🚀 Fast DB performance with HikariCP connection pooling
- 🧼 Input validation + sanitization
- 🪵 Structured logging (debug-friendly + professional)

---

## 🧭 Table of Contents

- [📌 Features](#-features)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 Project Structure](#-project-structure)
- [⚙️ Setup & Run](#️-setup--run)
- [🗃️ Database Schema](#️-database-schema)
- [🔐 Security Notes](#-security-notes)
- [🧪 Quick Test Flow](#-quick-test-flow)
- [🐛 Troubleshooting](#-troubleshooting)
- [🛣️ Roadmap](#️-roadmap)
- [📜 License](#-license)

---

## 📌 Features

✅ Authentication  
- Register new user  
- Login/logout  
- Change password  

✅ Accounts  
- Create account (SAVINGS / CHECKING / BUSINESS)  
- View accounts  
- Check balance  

✅ Transactions  
- Deposit  
- Withdraw  
- Transfer between accounts  
- Transaction history (if enabled via DAO method)

---

## 🛠️ Tech Stack

- ☕ Java 17+
- 🧩 JDBC (MySQL Connector)
- 🛢️ MySQL 8+
- ⚡ HikariCP (connection pooling)
- 🧱 Gradle (build tool)
- 🪵 SLF4J + Logback (logging)

> Uses Gradle’s Application plugin to run the CLI app via `gradle run`. [web:102]

---

## 📁 Project Structure

> Note: This repo is a Gradle multi-project layout where the main code lives in the `app/` module.

```bash
banking-system/
├── app/
│   ├── build.gradle
│   └── src/
│       ├── main/
│       │   ├── java/com/banking/
│       │   │   ├── App.java
│       │   │   ├── dao/
│       │   │   ├── models/
│       │   │   ├── service/
│       │   │   └── utils/
│       │   └── resources/
│       │       └── application.properties
│       └── test/
├── docs/
│   └── database-schema.sql
└── README.md
```

⚙️ Setup & Run
✅ Prerequisites
Java 17+

MySQL 8+

Gradle 7+ (or use the Gradle wrapper if available)

📥 Installation
Clone

bash
git clone https://github.com/<your-username>/banking-system.git
cd banking-system
Create DB + Tables
Run the SQL schema from:

bash
docs/database-schema.sql
Example (MySQL CLI):

bash
mysql -u root -p < docs/database-schema.sql
Configure database
Edit:

text
app/src/main/resources/application.properties
Example:

text
db.url=jdbc:mysql://localhost:3306/banking_system
db.username=root
db.password=YOUR_PASSWORD
db.driver=com.mysql.cj.jdbc.Driver
Build

bash
gradle clean build
Run

bash
gradle run
🗃️ Database Schema
Tables included:

👤 users

💳 accounts

🧾 transactions

🛡️ audit_logs

Schema file: docs/database-schema.sql

🔐 Security Notes
✅ Uses PreparedStatement to prevent SQL injection

✅ Passwords are hashed (ARGON2) — never stored in plaintext

✅ Input validation/sanitization applied before database operations

✅ Transaction-safe updates for transfers (rollback on failure)

✅ Connection pooling to avoid leaking DB connections

🧪 Quick Test Flow
Run the app and try:

📝 Register a user

🔑 Login

💳 Create an account

💰 Deposit money

💸 Withdraw money

🔁 Transfer to another account

👀 View balances

🐛 Troubleshooting
“Could not find or load main class …”
Ensure App.java is located at: app/src/main/java/com/banking/App.java

Ensure the package declaration at top of App.java is:

java
package com.banking;
CLI input not working / crashes on input
Run from an interactive terminal (VS Code Terminal / PowerShell).

If needed, configure Gradle run task to accept stdin:

text
tasks.named('run', JavaExec) {
    standardInput = System.in
}

🛣️ Roadmap
🧾 Transaction history UI option

🧑‍💼 Admin role (freeze accounts, view audit logs)

📈 Monthly statements

✅ Unit tests for DAO + Services

🌐 REST API version (Spring Boot) as v2

📜 License
This project is licensed under the MIT License — feel free to use and modify for learning and internships.


If you share your GitHub username/repo name, the clone URL + badge links can be filled in exactly.
