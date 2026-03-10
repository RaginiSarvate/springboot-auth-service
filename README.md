# Spring Boot Auth Service

A simple authentication microservice built using **Spring Boot** and **JWT** that supports user registration, login, and protected APIs using token-based authentication.

---

## Features

* User registration
* Secure login with JWT
* Password encryption using BCrypt
* Protected APIs using JWT authentication
* Spring Security integration
* JPA persistence
* In-memory H2 database
* Clean layered architecture

---

## Tech Stack

* Java 21
* Spring Boot
* Spring Security
* JWT (jjwt)
* Spring Data JPA
* Hibernate
* H2 Database
* Maven

---

## Project Architecture

Client → Controller → Service → Repository → Database

## Architecture Diagram

```
           +-----------+
           |  Client   |
           | (Postman) |
           +-----------+
                 |
                 | HTTP Request
                 v
        +-------------------+
        |   AuthController  |
        +-------------------+
                 |
                 v
        +-------------------+
        |    AuthService    |
        +-------------------+
                 |
                 v
        +-------------------+
        |  UserRepository   |
        +-------------------+
                 |
                 v
        +-------------------+
        |    H2 Database    |
        +-------------------+

JWT Authentication Flow

Client → Login → JWT Generated  
Client → Sends JWT in Authorization Header  
JWT Filter → Validates Token  
Spring Security → Allows Access to Protected APIs
```


### JWT Authentication Flow

Login → Generate JWT → Client stores token → Client sends token in Authorization header → JWT Filter validates token → Access protected APIs

---

## APIs

### Register User

POST /auth/register

Request Body

```json
{
  "email": "user@test.com",
  "password": "123456",
  "role": "USER"
}
```

Response

```
User registered successfully
```

---

### Login

POST /auth/login

Request Body

```json
{
  "email": "user@test.com",
  "password": "123456"
}
```

Response

```
JWT_TOKEN
```

---

### Protected API

GET /api/profile

Header

```
Authorization: Bearer <JWT_TOKEN>
```

Response

```
This is a protected endpoint
```

---

## Running the Project

Clone the repository

```
git clone https://github.com/YOUR_USERNAME/auth-service.git
```

Navigate into the project

```
cd auth-service
```

Run the application

```
mvn spring-boot:run
```

Server runs at

```
http://localhost:8080
```

---

## Future Improvements

* Refresh token support
* Role based access control (RBAC)
* PostgreSQL integration
* Docker containerization
* Swagger API documentation

---

## Author

Ragini Sarvate
