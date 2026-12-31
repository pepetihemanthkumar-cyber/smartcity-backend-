# SmartCity Backend — REST API

Spring Boot REST API powering the [SmartCity](https://github.com/pepetihemanthkumar-cyber/SmartCity) civic issue reporting and city services platform.

## Key Features

- **Authentication & Authorization:** Spring Security with stateless **JWT** (`jjwt`), role-based endpoints (`/api/role/admin`, `/api/role/user`), and **Google OAuth** ID token verification.
- **Issue Management API:** Full CRUD and status updates for civic issues (`/api/issues`, `/api/issues/{id}`, `/api/issues/{id}/status`).
- **City Management API:** CRUD endpoints for city records (`/city`).
- **File Uploads:** Image/file upload endpoint (`/api/upload`).
- **Persistence:** Spring Data JPA backed by **PostgreSQL**.
- **Container Ready:** Includes a `Dockerfile` and Maven Wrapper (`mvnw`).

## Tech Stack

- **Language & Framework:** Java 17, Spring Boot 3.3.5
- **Security:** Spring Security, JWT (`jjwt 0.11.5`), Google API Client
- **Data:** Spring Data JPA, PostgreSQL
- **Build & Deploy:** Maven, Lombok, Bean Validation, Docker

## API Overview

| Prefix | Endpoints | Purpose |
| :--- | :--- | :--- |
| `/api/auth` | `POST /register`, `POST /login`, `POST /google`, `GET /me` | Registration, login, Google OAuth, current user |
| `/api/issues` | `GET /`, `POST /`, `GET /{id}`, `PUT /{id}`, `PATCH /{id}/status`, `DELETE /{id}` | Civic issue tracking & status lifecycle |
| `/city` | `GET /`, `POST /`, `GET /{id}`, `PUT /{id}`, `DELETE /{id}` | City records CRUD |
| `/api` | `POST /upload`, `GET /test` | File upload & health check |
| `/api/role` | `GET /admin`, `GET /user`, `GET /test` | Role-based access endpoints |

## Local Setup

1. Ensure PostgreSQL is running and configure database/auth environment variables in `src/main/resources/application.properties`.
2. Run locally with Maven Wrapper:
   ```bash
   ./mvnw spring-boot:run
   ```
3. Or build & run via Docker:
   ```bash
   docker build -t smartcity-backend .
   docker run -p 8080:8080 smartcity-backend
   ```
