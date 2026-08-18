# Billing Application API

A Spring Boot REST API developed as part of the Zeraki Senior Software Engineer (Tech Lead) technical assessment.

## Tech Stack

- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA
- H2 Database
- Jakarta Validation
- Maven

## Implemented Features

### Customer Management
- Create a customer
- Retrieve all customers
- Retrieve a customer by ID
- Update a customer
- Delete a customer
- Unique email validation
- Request validation for required fields and email format

### Exception Handling
Centralized exception handling using `@RestControllerAdvice` for:
- Business rule violations — `400 Bad Request`
- Invalid request data — `400 Bad Request`
- Missing resources — `404 Not Found`

### Invoice Management
- Invoice domain model and customer relationship
- Invoice repository/service/controller structure
- Validation for:
  - Existing customer
  - Positive invoice amount
  - Future due date
- Invoice status model: `PENDING`, `PARTIALLY_PAID`, `PAID`

## Architecture

The application follows a layered architecture:

Controller → Service → Repository → Database

- **Controller:** Handles HTTP requests and responses
- **Service:** Contains business rules and application logic
- **Repository:** Handles persistence through Spring Data JPA
- **Model:** Defines the application's domain entities
- **Exception:** Provides centralized API error handling

## Running the Application

```bash
./mvnw spring-boot:run