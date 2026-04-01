# spring-data-api

> Spring Data API: Data access layer with Spring Data JPA, pagination, and caching

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
Java, Spring Boot, PostgreSQL, JOOQ, Docker

## 🏗️ Architecture
Three-tier architecture: Java, Spring Boot backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/spring-data-api
cd spring-data-api

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
