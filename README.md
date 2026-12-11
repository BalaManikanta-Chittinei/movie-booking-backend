# 🎬 Movie Booking Application

A RESTful backend application developed using Java, Spring Boot,
Spring Data JPA, Hibernate, and MySQL.

The application provides backend functionality for managing movies,
cinemas, screens, users, and bookings, with secure authentication
and authorization using Spring Security and JWT.

## 🚀 Project Overview

The Movie Booking Application demonstrates backend development
concepts including REST API design, database relationships,
authentication, validation, exception handling, and transaction
management.

### 📊 Project Highlights

| Metric | Details |
|--------|---------|
| REST API Endpoints | 22 |
| Functional Areas | 6 |
| REST Controllers | 6 |
| JPA Entities | 5 |
| API Testing | Postman |
| Automated Test Methods | 1 |
| Backend Framework | Spring Boot |
| Database | MySQL |

## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| Programming Language | Java |
| Backend Framework | Spring Boot |
| API Development | Spring Web, REST APIs |
| ORM | Spring Data JPA, Hibernate |
| Database | MySQL |
| Security | Spring Security, JWT, BCrypt |
| Validation | Jakarta Bean Validation |
| Build Tool | Maven |
| API Testing | Postman |
| Version Control | Git, GitHub |

## ✨ Key Features

### 1. User Management
- User management functionality
- CRUD operations
- Input validation
- Database persistence

### 2. Movie Management
- Movie information management
- CRUD operations
- Pagination support

### 3. Cinema Management
- Cinema information management
- Database relationships
- RESTful API operations

### 4. Screen Management
- Screen information management
- Cinema and screen relationships
- Database operations

### 5. Booking Management
- Movie booking functionality
- Booking data management
- Transaction management

### 6. Authentication and Security
- JWT-based authentication
- Spring Security integration
- BCrypt password hashing
- Protected REST API endpoints

## 🗄️ Database Design

The application contains 5 JPA entities:

1. User
2. Movie
3. Cinema
4. Screen
5. Booking

Database operations are implemented using Spring Data JPA
and Hibernate.

## 🔐 Security Implementation

Security features include:

- Spring Security configuration
- JWT authentication
- BCrypt password hashing
- Authentication and authorization
- Secured API endpoints

## ⚙️ Backend Implementation

The application includes:

- RESTful API development
- CRUD operations
- Spring Data JPA repositories
- Entity relationships
- Input validation
- Global exception handling
- Pagination
- Transaction management
- Application logging

## 🧪 API Testing

REST APIs were manually tested using Postman.

Testing activities included:

- Sending HTTP requests
- Verifying API responses
- Checking HTTP status codes
- Testing CRUD functionality
- Validating authentication behavior
- Checking application error responses

The project also contains an identified automated test method.

Note: Automated code coverage has not been measured.

## 📂 Application Architecture

The backend follows a layered architecture:

Controller Layer
    |
Service Layer
    |
Repository Layer
    |
Database (MySQL)

### Controller Components

- AuthenticationController
- UserController
- MovieController
- CinemaController
- ScreenController
- BookingController

## ▶️ Running the Application

### Prerequisites

- Java (compatible with the project's pom.xml)
- Maven
- MySQL
- Postman (optional, for API testing)

### Steps

1. Clone the repository.
2. Open the project in your preferred Java IDE.
3. Configure the MySQL connection in the Spring Boot configuration.
4. Configure the required security properties.
5. Build the application using Maven.
6. Start the Spring Boot application.
7. Test the available endpoints using Postman.

### Maven Commands

Build the project:

    mvn clean install

Run the application:

    mvn spring-boot:run

## 🎯 Key Learning Outcomes

This project helped strengthen practical knowledge of:

- Java backend development
- REST API design
- Spring Boot application architecture
- Relational database design
- Spring Data JPA and Hibernate
- JWT authentication
- Exception handling and validation
- API testing with Postman
- Git and GitHub version control

## 👨‍💻 Developer

**Chittineni Bala Manikanta**

Java Backend Developer

GitHub:
https://github.com/BalaManikanta-Chittinei

## 📌 Project Status

Backend implementation completed as a hands-on learning project.
