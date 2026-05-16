# OnlineOrder

A full-stack food ordering web application where customers can browse restaurants, explore menus, manage a shopping cart, and place orders.

## Project Structure

```
OnlineOrder/
├── backend/      # Spring Boot REST API + PostgreSQL
└── frontend/     # React frontend (Visual Studio)
```

## Tech Stack

### Backend
- **Java 21** + **Spring Boot 4**
- **Spring Security** — session-based authentication
- **Spring Data JDBC** — database access
- **PostgreSQL 15** — relational database
- **Caffeine** — in-memory caching (60s TTL)
- **Docker Compose** — local database setup
- **Gradle** — build tool

### Frontend
- React (see `frontend/`)

## Features

- User registration and login
- Browse all restaurants and their menus
- Add menu items to a personal cart
- View cart with itemised total
- Checkout to place an order

## API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/signup` | No | Register a new customer |
| GET | `/restaurants/menu` | Yes | List all restaurants with menus |
| GET | `/restaurant/{id}/menu` | Yes | Get menu for a specific restaurant |
| GET | `/cart` | Yes | View current user's cart |
| POST | `/cart` | Yes | Add a menu item to cart |
| POST | `/cart/checkout` | Yes | Checkout and clear cart |

## Database Schema

```
customers ──< carts ──< order_items >── menu_items >── restaurants
              │
              └── authorities
```

- **customers** — registered users
- **carts** — one cart per customer
- **order_items** — items added to a cart
- **menu_items** — dishes belonging to a restaurant
- **restaurants** — restaurant listings
- **authorities** — Spring Security roles

## Getting Started

### Prerequisites

- Java 21
- Docker Desktop

### 1. Start the database

```bash
docker compose up -d
```

This starts a PostgreSQL instance on port `5433`. The schema and seed data are applied automatically on first run.

### 2. Run the backend

```bash
cd backend
./gradlew bootRun
```

The API will be available at `http://localhost:8080`.

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `localhost` | PostgreSQL host |
| `DATABASE_PORT` | `5433` | PostgreSQL port |
| `DATABASE_USERNAME` | `postgres` | Database user |
| `DATABASE_PASSWORD` | `secret` | Database password |
| `INIT_DB` | `always` | Whether to run schema init on startup |

## Running Tests

```bash
cd backend
./gradlew test
```
