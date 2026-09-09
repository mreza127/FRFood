# FRFood 🍔

FRFood is a food ordering and delivery platform built entirely in **plain Java** — a custom HTTP backend (no frameworks, just `com.sun.net.httpserver`) paired with a **JavaFX (FXML)** desktop client. It supports four roles — **buyers**, **sellers (restaurant owners)**, **couriers**, and **admins** — covering the full flow from browsing restaurants to ordering, paying, and delivering food.

## ✨ Features

- **Authentication** — register, login, logout, and profile management, secured with JWT and bcrypt-hashed passwords
- **Restaurants & Menus** — create and manage restaurants, add/update food items and menus
- **Ordering** — browse vendors, build a cart, place orders, and track order history
- **Payments & Wallet** — online payments, in-app wallet top-up, and transaction history
- **Coupons** — create and redeem discount coupons
- **Ratings & Favorites** — rate food/restaurants and save favorites
- **Delivery** — couriers can view available deliveries and accept orders
- **Admin panel** — manage users, transactions, and coupons across the platform

## 🛠 Tech Stack

**Backend**
- Java 17, built on the JDK's built-in `HttpServer` (no web framework)
- MySQL (via `mysql-connector-java`), with SQLite driver also available
- Jackson for JSON serialization
- JJWT for authentication tokens
- jBCrypt for password hashing
- Maven for build/dependency management

**Frontend**
- Java 17 + JavaFX 20 (FXML views + ControlsFX components)
- Communicates with the backend over HTTP, using Jackson for JSON

## 📁 Project Structure

```
FRFood/
├── backEnd/
│   └── src/main/java/org/FRFood/
│       ├── HTTPHandler/   # HTTP endpoint handlers (Auth, Restaurant, Order, Admin, Courier, Buyer)
│       ├── DAO/           # Data access layer (JDBC)
│       ├── entity/        # Domain models (User, Order, Food, Restaurant, ...)
│       ├── util/          # JWT, validation, DB connection, error/JSON helpers
│       └── Main.java      # Server entry point
│   └── src/main/resources/
│       └── frdb.sql       # MySQL schema
└── frontEnd/
    └── src/main/java/org/FRFood/frontEnd/
        ├── controller/    # FXML controllers
        ├── entity/        # Client-side models
        ├── Util/          # Session management, HTTP client helpers
        └── App.java       # JavaFX entry point
    └── src/main/resources/frontEnd/
        └── *.fxml         # UI screens (login, home, cart, panel, ...)
```

## 🚀 Getting Started

### Prerequisites
- JDK 17+
- Maven
- MySQL Server

### 1. Set up the database
Create a MySQL database and load the provided schema:

```bash
mysql -u root -p -e "CREATE DATABASE frdb"
mysql -u root -p frdb < backEnd/src/main/resources/frdb.sql
```

Then update the credentials in `backEnd/src/main/java/org/FRFood/util/DBConnector.java` to match your local MySQL setup:

```java
private static final String url = "jdbc:mysql://localhost:3306/frdb";
private static final String user = "root";
private static final String password = "your_password";
```

### 2. Run the backend

```bash
cd backEnd
mvn compile exec:java
```

The server starts on **`http://localhost:8080`**.

### 3. Run the frontend

```bash
cd frontEnd
mvn javafx:run
```

This launches the JavaFX desktop client, which talks to the backend over HTTP.

## 🔌 API Overview

| Base Path | Handles |
|---|---|
| `/auth` | Register, login, logout, profile |
| `/restaurants` | Restaurant creation & management |
| `/wallet`, `/payment`, `/transactions` | Wallet top-up, payments, transaction history |
| `/admin` | Users, transactions, coupons (admin only) |
| `/deliveries` | Courier order pickup & delivery |
| `/vendors`, `/items`, `/coupons`, `/ratings`, `/favorites`, `/top` | Browsing, ordering, coupons, ratings, favorites, top lists |

## 🗺 Roadmap / Ideas

- [ ] Containerize with Docker Compose (app + MySQL)
- [ ] Add automated tests
- [ ] Move to a proper web frontend / mobile client

## 📄 License

No license specified yet — consider adding one (e.g. MIT) if you want others to reuse this code.
