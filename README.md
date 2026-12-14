# FRFood

A food ordering and delivery platform in plain Java: a custom HTTP backend (`com.sun.net.httpserver`, no web framework) and a JavaFX desktop client.

## Features
- Four roles: buyer, seller, courier and admin
- Registration and login with JWT and bcrypt password hashing
- Restaurant and menu management
- Cart, orders, order history, wallet and transactions
- Coupons, ratings and favorites
- Admin panel for users, transactions and coupons

## Tech Stack
Java 17 · JavaFX 20 · MySQL (JDBC) · Jackson · JJWT · jBCrypt · Maven

## Structure
- `backEnd/`: HTTP handlers, DAO layer, entities, utilities, SQL schema
- `frontEnd/`: FXML views, controllers, HTTP client helpers

## Getting Started
Requires JDK 17+, Maven and MySQL.

```bash
mysql -u root -p -e "CREATE DATABASE frdb"
mysql -u root -p frdb < backEnd/src/main/resources/frdb.sql

export DB_PASSWORD=your_mysql_password
export JWT_SECRET=a_random_string_of_at_least_32_characters

cd backEnd && mvn compile exec:java     # http://localhost:8080
cd frontEnd && mvn javafx:run           # in a second terminal
```

The database user is `root` (see `DBConnector.java`).

## Team
Two-person course project.
- **Mohammadreza Razavian** ([@mreza127](https://github.com/mreza127)): mainly backend (DAO layer, HTTP handlers, utilities, coupons, ratings)
- **Mobin Foroghi**: mainly the JavaFX client, plus parts of the DAO layer and admin queries
