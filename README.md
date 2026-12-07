# Hotel_Management_System
A complete Hostel Management System backend built using Java, Spring Boot, and MySQL. Features include JWT authentication, role-based access control, student management, room allocation, fee management, complaint tracking, visitor management, leave requests, notifications, and RESTful APIs with Swagger documentation.
Hostel Management System – Backend
A RESTful backend for hostel operations, built with Java 21, Spring Boot 3.4, Spring Data JPA, MySQL, Spring Security and JWT.
Features
- JWT-based login and registration.
- BCrypt password hashing.
- Role-based access: ADMIN, WARDEN, STUDENT.
- Student, room and room-allocation management.
- Payment records, complaints, visitor logs and leave requests.
- Notifications and dashboard summary counts.
- MySQL persistence with Spring Data JPA / Hibernate.
- Request validation for authentication DTOs and centralized HTTP error handling.
- Swagger / OpenAPI documentation.
- Dockerfile and Docker Compose setup.
- Spring Boot Actuator health endpoint.
Technology Stack
Technology	Purpose
Java 21	Programming language
Spring Boot 3.4	Backend framework
Spring Web	REST APIs
Spring Data JPA / Hibernate	Persistence and ORM
MySQL 8	Relational database
Spring Security	Authentication and authorization
JJWT	JWT token generation and validation
BCrypt	Password hashing
Maven	Build tool
Swagger / OpenAPI	API documentation
Docker	Containerization


Project Structure
hostel-management-backend/
├── src/main/java/com/example/hostel/
│   ├── config/          # Security configuration
│   ├── controller/      # REST API controllers
│   ├── dto/             # Authentication DTOs
│   ├── exception/       # Global exception handling
│   ├── model/           # JPA entities and enums
│   ├── repository/      # Spring Data repositories
│   ├── security/        # JWT service and filter
│   ├── service/         # Business services
│   └── HostelManagementApplication.java
├── src/main/resources/
│   └── application.yml
├── database/init.sql
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md
Prerequisites
- JDK 21+
- Maven 3.9+
- MySQL 8+ (or Docker)
Check installations:
java -version
mvn -version
mysql --version
Getting Started
1. Clone or extract the project
git clone <your-repository-url>
cd hostel-management-backend
If you downloaded the ZIP, extract it and open the project folder in your IDE.
2. Create the database
Start MySQL and run:
CREATE DATABASE hostel_management;
3. Configure database credentials
The default configuration uses:
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/hostel_management?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
    username: root
    password: root
Change these values to match your local MySQL setup. Prefer environment variables over committing credentials.
4. Run the application
From the project root:
mvn clean install
mvn spring-boot:run
The API starts at http://localhost:8080.
Environment Variables
Variable	Default	Description
DB_URL	Local MySQL JDBC URL	Database connection
DB_USERNAME	root	MySQL username
DB_PASSWORD	root	MySQL password
JWT_SECRET	Development-only secret	Base64-encoded JWT signing secret
JWT_EXPIRATION_MS	86400000	Token lifetime in milliseconds


Use a unique, randomly generated Base64 secret with at least 256 bits of key material in deployment. Never use the sample development secret in production.
Authentication
Register a student
POST /api/auth/register
{
  "fullName": "Aarav Sharma",
  "email": "aarav@example.com",
  "password": "StrongPass123"
}
Public registration always creates a STUDENT account. A user cannot assign themselves an admin or warden role.
Login
POST /api/auth/login
{
  "email": "aarav@example.com",
  "password": "StrongPass123"
}
The response contains a JWT. Send it with protected requests:
Authorization: Bearer <your-jwt-token>
Create the first administrator
Register the intended admin account first. Then, using a trusted MySQL administrator account, promote it:
UPDATE users
SET role = 'ADMIN'
WHERE email = 'admin@example.com';
Log in again to receive a token with the updated role. Do not expose role assignment through a public endpoint.
API Endpoints
All paths are relative to http://localhost:8080.
Method	Endpoint	Access	Purpose
POST	/api/auth/register	Public	Register student
POST	/api/auth/login	Public	Login and receive JWT
GET	/api/students	Admin, Warden	List students
GET/POST	/api/students/{id} / /api/students	Admin/Warden read; Admin write	Student records
GET/POST	/api/rooms/{id} / /api/rooms	Admin/Warden read; Admin write	Room records
CRUD	/api/allocations	Admin/Warden read; Admin write	Room allocations
CRUD	/api/payments	Admin/Warden read; Admin write	Payment records
CRUD	/api/complaints	Admin/Warden read; Admin write	Complaints
CRUD	/api/visitors	Admin/Warden read; Admin write	Visitor records
CRUD	/api/leaves	Admin/Warden read; Admin write	Leave requests
CRUD	/api/notifications	Admin/Warden read; Admin write	Notifications
GET	/api/dashboard	Admin, Warden	Dashboard counts
GET	/actuator/health	Public	Health status


For each resource, CRUD means collection GET, item GET /{id}, POST, PUT /{id} and DELETE /{id}.
Example: create a student
POST /api/students (Admin token required)
{
  "admissionNumber": "HMS-2026-001",
  "fullName": "Aarav Sharma",
  "email": "aarav@example.com",
  "phone": "9876543210",
  "guardianName": "Rajesh Sharma",
  "guardianPhone": "9876501234",
  "course": "B.Tech CSE",
  "studyYear": 2,
  "admissionDate": "2026-07-01"
}
Example: create a room
POST /api/rooms (Admin token required)
{
  "building": "Block A",
  "roomNumber": "101",
  "capacity": 3,
  "monthlyFee": 6500.00,
  "roomType": "TRIPLE",
  "active": true
}
Example: create a room allocation
Use existing student and room IDs:

POST /api/allocations
{
  "student": { "id": 1 },
  "room": { "id": 1 },
  "startDate": "2026-07-01",
  "active": true
}
Swagger Documentation
After the application starts:
- Swagger UI: http://localhost:8080/swagger-ui/index.html
- OpenAPI JSON: http://localhost:8080/v3/api-docs
Use Swagger's Authorize control to enter a bearer token for protected APIs.
Docker Setup
Run the application and MySQL together:
docker compose up --build
Stop containers:
docker compose down
Stop containers and delete the Docker database volume (this deletes its data):
docker compose down -v
Database
Hibernate creates and updates tables from the JPA entity classes on startup (spring.jpa.hibernate.ddl-auto: update).

The main entities are:
- users
- students
- rooms
- room_allocations
- payments
- complaints
- visitors
- leave_requests
- notifications
Important Production Notes
This is a functional development foundation, not a security-audited production deployment. Before using real student or payment data:
1. Replace direct JPA entity request/response handling with dedicated DTOs. Never expose the User entity or password hashes.
2. Add student ownership checks and self-service endpoints. In this version, student accounts do not have dedicated APIs to access only their own records.
3. Add transactional business rules for room capacity, overlapping allocations, date ranges and payment status changes.
4. Integrate a payment provider and verify payment callbacks on the server. A client-submitted PAID status is not proof of payment.
5. Add audit logs, rate limiting, token revocation/refresh strategy and account recovery.
6. Configure CORS for trusted frontend origins and deploy behind HTTPS.
7. Use Flyway or Liquibase migrations and set Hibernate ddl-auto to validate in production.
8. Store secrets in a secret manager and use strong, unique database credentials.
9. Add integration/security tests, backups, monitoring and alerts.
Never deploy with the sample JWT secret or default database password.
Future Improvements
- Student self-service profile and dashboard.
- Room availability and capacity validation.
- Leave approval and complaint-resolution workflows.
- Visitor check-in/check-out actions.
- Monthly fee generation and payment gateway integration.
- Email/SMS notifications and fee reminders.
- Pagination, filtering and sorting.
- Audit history, reports and automated tests.
Project: Hostel Management System – Backend
Stack: Java, Spring Boot, MySQL, Spring Security, JWT
