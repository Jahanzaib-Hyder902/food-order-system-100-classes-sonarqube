# Food Order System 🍜

A full-stack food ordering and delivery management system built with Spring Boot, designed for restaurant businesses. Includes an admin dashboard for restaurant staff and a WeChat Mini Program for customers.

## Tech Stack

**Backend**: Java 17, Spring Boot 3.1.2, MyBatis, JWT, Spring Cache

**Database**: MySQL 8.0, Redis

**Cloud Services**: Alibaba Cloud OSS (file storage)

**Build Tool**: Maven (multi-module)

## Project Structure

```
Food-order-System/
├── sky-server/        # Core business module (Controllers, Services, Mappers)
├── sky-common/        # Shared utilities (Result wrapper, JWT, exceptions, constants)
├── sky-pojo/          # Data definitions (Entity, DTO, VO)
├── demo/              # Database SQL scripts
└── pom.xml            # Parent POM, dependency version management
```

## Features

### Admin Dashboard
- Employee management (CRUD, enable/disable accounts)
- Category management (dish categories, combo categories)
- Dish management (create, update, upload images, enable/disable)
- Combo meal management
- Order management (accept, reject, deliver, cancel)
- Data statistics and reporting (revenue, order count, sales ranking)
- Real-time new order notifications via WebSocket

### Customer (WeChat Mini Program)
- WeChat login
- Browse dishes and combo meals by category
- Shopping cart
- Place orders and online payment
- Order history
- Delivery address management

## Architecture

```
Client Request
     │
     ▼
 Controller ──── receives request, calls Service
     │
     ▼
  Service ────── business logic, data conversion (DTO ↔ Entity ↔ VO)
     │
     ▼
  Mapper ──────── MyBatis interface, interacts with MySQL
     │
     ▼
  MySQL / Redis
```

## Database

The system uses 11 core tables:

| Table | Description |
|-------|-------------|
| employee | Staff accounts |
| category | Dish/combo categories |
| dish | Dish information |
| dish_flavor | Dish flavor options |
| setmeal | Combo meals |
| setmeal_dish | Combo-dish relationships |
| orders | Customer orders |
| order_detail | Order line items |
| user | WeChat users |
| address_book | Delivery addresses |
| shopping_cart | Shopping cart items |

## Getting Started

### Prerequisites
- Java 17
- MySQL 8.0
- Redis
- Maven

### Setup

1. Clone the repository
```bash
git clone https://github.com/zxt0828/Food-order-System.git
cd Food-order-System
```

2. Create database and import schema
```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS sky_take_out;"
mysql -u root -p sky_take_out < demo/mysql.sql
```

3. Create config file at `sky-server/src/main/resources/application-env.yml`
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/sky_take_out
    username: root
    password: your_mysql_password
  data:
    redis:
      password: your_redis_password
```

4. Run the application
```bash
mvn spring-boot:run -pl sky-server
```

The server starts at `http://localhost:8080`.

## Reference

Based on the [Sky Take Out](https://github.com/Sonder-MX/sky-take-out) project by Sonder-MX.
