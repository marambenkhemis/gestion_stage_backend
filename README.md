# GestionStage – Backend

## Project Overview

GestionStage is an internship application management system developed using Spring Boot.

The backend provides REST APIs for user management, authentication and internship application processing.

It manages two main user roles: STAGIAIRE and ADMIN.

## Technologies Used

- Java 17
- Spring Boot 4.0.1
- Spring Data JPA
- Spring Security
- Hibernate
- MySQL
- Maven

## Main Features

### Authentication
- User login using email and password.
- User logout endpoint.
- Management of user roles.

### User Management
- Create users.
- Update user profiles.
- Manage user information.

### Internship Application Management
- Submit an internship application.
- Retrieve all applications.
- Validate an application.
- Reject an application.
- Track application status.

### Application Status

Applications have three possible statuses:

- EN_ATTENTE: Application waiting for review.
- VALIDEE: Application validated.
- REJETEE: Application rejected.

## Project Structure

```text
src/main/java/com/example/gestionstage/
│
├── config/
│   └── SecurityConfig.java
│
├── controller/
│   ├── AuthController.java
│   ├── CandidatureController.java
│   └── UserController.java
│
├── dto/
│   ├── LoginRequest.java
│   ├── LoginResponse.java
│   └── UpdateProfilRequest.java
│
├── exception/
│   └── ResourceNotFoundException.java
│
├── model/
│   ├── Candidature.java
│   ├── User.java
│   └── enums/
│       ├── Role.java
│       └── Statut.java
│
├── repository/
│   ├── CandidatureRepository.java
│   └── UserRepository.java
│
├── service/
│   ├── AuthService.java
│   ├── CandidatureService.java
│   └── UserService.java
│
└── GestionstageApplication.java
```

## REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/login` | User login |
| POST | `/api/auth/logout` | User logout |
| POST | `/api/users` | Create a user |
| PUT | `/api/users/{id}` | Update user profile |
| POST | `/api/candidatures/submit/{userId}` | Submit an application |
| GET | `/api/candidatures` | Retrieve all applications |
| PUT | `/api/candidatures/valider/{id}` | Validate an application |
| PUT | `/api/candidatures/rejeter/{id}` | Reject an application |

## Database Configuration

The backend uses MySQL.

Create the database:

```sql
CREATE DATABASE gestion_stage;
```

Configure your database credentials using environment variables or your local application configuration.

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/gestion_stage
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
```

Do not publish database passwords or sensitive credentials.

## Installation and Execution

### Prerequisites
- JDK 17
- Maven
- MySQL Server

### 1. Clone the repository

```bash
git clone https://github.com/marambenkhemis/gestion_stage_backend
```

### 2. Navigate to the project

```bash
cd gestion_stage_backend
```

### 3. Configure MySQL

Create the database and configure the connection credentials.

### 4. Run the application

On Windows:

```bash
mvnw.cmd spring-boot:run
```

Or:

```bash
mvn spring-boot:run
```

The backend runs at:

http://localhost:8082

## Architecture

The application follows a layered architecture:

- **Controller:** Handles HTTP requests.
- **Service:** Contains business logic.
- **Repository:** Handles database access.
- **Model:** Defines application entities.
- **DTO:** Transfers data between client and server.
- **Config:** Defines security configuration.

## Project

GestionStage – Internship Application Management System
