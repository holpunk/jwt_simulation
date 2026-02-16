# JWT Authentication Simulation

This is a simulation of JWT-based authentication for an API using Spring Boot 3 and Spring Security 6.

## Prerequisites

- Java 17
- Maven

## Setup

1. Clone the repository.
2. Build the project using Maven:
   ```bash
   mvn clean install
   ```
3. Run the application:
   ```bash
   mvn spring-boot:run
   ```

## API Endpoints

### specific endpoints

- **POST /api/v1/auth/authenticate**
  - Authenticate a user and get a JWT token.
  - **Request Body:**
    ```json
    {
      "email": "user@example.com",
      "password": "password"
    }
    ```
  - **Response:**
    ```json
    {
      "token": "eyJhbGciOiJIUzI1NiJ9..."
    }
    ```

- **GET /api/v1/demo-controller**
  - A secured endpoint that requires a valid JWT token.
  - **Headers:**
    - `Authorization: Bearer <your-token>`
  - **Response:**
    - `Hello from secured endpoint`

## How it works

1. **Authentication**: The user sends their credentials to `/api/v1/auth/authenticate`. The `AuthenticationService` authenticates the user using Spring Security's `AuthenticationManager`. If successful, a JWT token is generated and returned.
2. **Accessing Secured Endpoints**: For subsequent requests to secured endpoints (e.g., `/api/v1/demo-controller`), the client includes the JWT token in the `Authorization` header (`Bearer <token>`).
3. **Filtering**: The `JwtAuthenticationFilter` intercepts each request, extracts the JWT token, validates it, and sets the `Authentication` in the `SecurityContext`.

## Project Structure

- `config`: Contains security configuration (`SecurityConfig`), application configuration (`ApplicationConfig`), and the JWT filter (`JwtAuthenticationFilter`).
- `controller`: Contains the REST controllers (`AuthenticationController`, `DemoController`).
- `model`: Contains the request and response models (`AuthRequest`, `AuthResponse`).
- `service`: Contains the business logic for authentication (`AuthenticationService`).
- `util`: Contains the JWT utility class (`JwtUtil`).

## Note

This is a simulation. In a production environment, you should use a database to store users and roles, and secure the JWT secret key properly (e.g., using environment variables or a secrets manager).
