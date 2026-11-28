# 🏦 Bank Management System Backend

A secure, RESTful banking backend built with **Java 21, Spring Boot 3.3.5, and MySQL**. This project demonstrates backend engineering practices including JWT authentication, role-based authorization, transactional operations, concurrency-safe fund transfers, and paginated transaction history.

## 📌 Table of Contents

- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [API Endpoints](#-api-endpoints)
- [Fund Transfer Concurrency](#-fund-transfer-concurrency-and-deadlock-prevention)
- [Getting Started](#-getting-started)
- [Environment Configuration](#-environment-configuration)
- [Running Tests](#-running-tests)
- [API Documentation](#-api-documentation)
- [Security Practices](#-security-practices)

## ✨ Key Features

### 🔐 Authentication & Security
- Stateless authentication using JSON Web Tokens (JWT).
- Role-based authorization for `CUSTOMER` and `ADMIN` users.
- Secure password hashing using BCrypt.
- Protected REST endpoints using Spring Security.
  
### 🛡️ Security Configuration
- JWT secret and database credentials are configured through environment variables.
- Role-based access is enforced at the API endpoint level.
- Spring Security manages authentication and authorization.
  
### 💳 Account Management
- Automatic generation of 12-digit account numbers.
- Support for `SAVINGS` and `CHECKING` account types.
- Account status management: `ACTIVE`, `INACTIVE`, `FROZEN`, and `CLOSED`.
- Authenticated customers can view their own accounts.

### 💰 Banking Transactions
- Deposit and withdrawal operations with transactional balance updates.
- `BigDecimal` for precise monetary calculations.
- Insufficient-balance validation using `InsufficientBalanceException`.
- Fund transfers with database-level pessimistic locking.
- Transaction history with pagination, sorting, type filtering, and date-range filtering.

### 🛡️ Administrative Operations
- Customer and account management.
- Account status management.
- System-wide transaction auditing.
- Detailed transaction record retrieval.

### 📚 API Documentation
- OpenAPI 3 documentation.
- Interactive Swagger UI for exploring and testing REST endpoints.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Language | Java 21 (LTS) |
| Backend Framework | Spring Boot 3.3.5 |
| REST API | Spring MVC |
| Security | Spring Security, JWT, BCrypt |
| Persistence | Spring Data JPA, Hibernate ORM 6.5 |
| Database | MySQL 8.0 |
| API Documentation | Springdoc OpenAPI 2.5.0 |
| Build Tool | Apache Maven |
| Testing | Maven test lifecycle, project test suite |

## 🏗️ System Architecture

The application follows a layered architecture that separates HTTP handling, business logic, persistence, and database operations.

```text
                 Client / Swagger UI
                         |
                         v
              Spring Security Filter Chain
                 (JWT Authentication)
                         |
                         v
                   REST Controllers
        (Auth, Account, Transaction, Admin)
                         |
                         v
                    Service Layer
          (Business Logic and Transactions)
                         |
                         v
                Spring Data JPA Repositories
             (Queries, Pagination, Locking)
                         |
                         v
                    MySQL Database
```

### Architectural Highlights

- **Controller layer:** Handles HTTP requests and responses.
- **Service layer:** Implements business rules and transactional operations.
- **Repository layer:** Manages database access through Spring Data JPA.
- **Security layer:** Validates JWTs and enforces endpoint authorization.
- **Database layer:** Persists users, accounts, and transaction records.

## 🔗 API Endpoints

The following table summarizes the documented API routes and their access requirements.

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/health` | Public | Health check |
| `POST` | `/api/auth/register` | Public | Register a customer |
| `POST` | `/api/auth/login` | Public | Authenticate and obtain a JWT |
| `GET` | `/v3/api-docs/**` | Public | OpenAPI specification |
| `GET` | `/swagger-ui.html` | Public | Swagger UI |
| `POST` | `/api/accounts` | Customer | Create a bank account |
| `GET` | `/api/accounts/my` | Customer | View own accounts |
| `GET` | `/api/accounts/{accountNumber}` | Customer / Admin | View account details |
| `POST` | `/api/accounts/{accountNumber}/deposit` | Customer / Admin | Deposit funds |
| `POST` | `/api/accounts/{accountNumber}/withdraw` | Customer / Admin | Withdraw funds |
| `POST` | `/api/accounts/transfer` | Customer | Transfer funds |
| `GET` | `/api/accounts/{accountNumber}/transactions` | Customer / Admin | View transaction history |
| `GET` | `/api/admin/customers` | Admin | List customers |
| `GET` | `/api/admin/accounts` | Admin | List accounts |
| `PATCH` | `/api/admin/accounts/{accountNumber}/status` | Admin | Update account status |
| `GET` | `/api/admin/transactions` | Admin | Audit system transactions |
| `GET` | `/api/admin/transactions/{ref}` | Admin | Retrieve transaction details |

**Authentication:** Protected endpoints require a valid JWT in the HTTP `Authorization` header.

```http
Authorization: Bearer <your-jwt-token>
```

Actual access permissions are enforced by the application's Spring Security configuration.

## 🔒 Fund Transfer Concurrency and Deadlock Prevention

Fund transfers require careful handling because multiple requests may attempt to update the same accounts simultaneously.

This project uses the following strategy:

1. **Pessimistic write locking:** Account records are locked using `LockModeType.PESSIMISTIC_WRITE`, allowing the database to coordinate concurrent updates.
2. **Deterministic lock ordering:** Account numbers are compared before acquiring locks. Accounts are locked in ascending order, regardless of the transfer direction.
3. **Transactional execution:** Transfer operations execute within a transactional service method so related database changes are managed together.
4. **Balance validation:** Insufficient-balance checks prevent withdrawals and transfers from exceeding available funds.

For example, simultaneous transfers from account A to B and from B to A acquire locks in the same order. This avoids the circular lock ordering that can otherwise cause deadlocks in this scenario.

## 🚀 Getting Started

### Prerequisites

Install the following before running the application:

- Java Development Kit (JDK) 21
- Apache Maven 3.8 or later
- MySQL Server 8.0

Verify your Java and Maven installations:

```bash
java -version
mvn -version
```

### 1. Clone the Repository

```bash
git clone https://github.com/Jayraj-Deshmukh/bank-management-system.git
cd bank-management-system
```

If your backend is in a subdirectory, navigate to it before running the following commands.

### 2. Configure MySQL

Create the database:

```sql
CREATE DATABASE bank_management_db;
```

Ensure your MySQL server is running and that the configured database user has the required permissions.

### 3. Configure Environment Variables

The application expects database credentials and a JWT signing secret to be supplied through environment variables.

| Variable | Required | Description |
|---|---|---|
| `DB_URL` | Yes | JDBC connection URL |
| `DB_USERNAME` | Yes | MySQL username |
| `DB_PASSWORD` | Yes | MySQL password |
| `JWT_SECRET` | Yes | Secure JWT signing secret |
| `JWT_EXPIRATION` | No | Token expiration in milliseconds; default `86400000` |
| `PORT` | No | Server port; default `8080` |

Example configuration values:

```text
DB_URL=jdbc:mysql://localhost:3306/bank_management_db
DB_USERNAME=root
DB_PASSWORD=your_database_password
JWT_SECRET=your_secure_256_bit_or_stronger_secret
JWT_EXPIRATION=86400000
PORT=8080
```

Replace the example credentials with your own values. Do not commit real passwords or signing secrets to GitHub.

**Windows PowerShell example:**

```powershell
$env:DB_URL="jdbc:mysql://localhost:3306/bank_management_db"
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_database_password"
$env:JWT_SECRET="your_secure_secret_key"
$env:JWT_EXPIRATION="86400000"
$env:PORT="8080"
```

Keep these variables in the same PowerShell session when starting the application.

### 4. Build the Application

Run the following command from the backend directory containing `pom.xml`:

```bash
mvn clean package -DskipTests
```

This builds the application without running the tests.

### 5. Start the Backend

Run the generated JAR file:

```bash
java -jar target/bank-management-system-0.0.1-SNAPSHOT.jar
```

If startup succeeds, the API should be available at:

```text
http://localhost:8080
```

The application must connect successfully to MySQL and load its required configuration before the API can operate.

## 🧪 Running Tests

Execute the project's test suite using Maven:

```bash
mvn clean test
```

To build the application
