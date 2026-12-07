# Hostel Management System – Backend

Java 25 + Spring Boot 3.5 + MySQL REST API with JWT authentication, BCrypt password hashing, role-based access (`ADMIN`, `WARDEN`, `STUDENT`), JPA, validation, Swagger and Docker Compose.

## Requirements
Java 25+, Maven 3.9+, MySQL 8+ (or Docker).

## Run locally
1. Start MySQL and create database `hostel_management` (the JDBC URL also supports createDatabaseIfNotExist).
2. Set `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, and `JWT_SECRET` environment variables as required.
3. Run `mvn spring-boot:run`.
4. Swagger UI: http://localhost:8080/swagger-ui/index.html
5. Health: http://localhost:8080/actuator/health

Or run everything with `docker compose up --build`.

## First admin account
Public registration always creates a STUDENT and does not accept a role from client input. Register an account, then promote it using SQL:
```sql
UPDATE users SET role='ADMIN' WHERE email='admin@example.com';
```
Log in again to receive a JWT with ADMIN role. Never expose this SQL capability in a public API.

## Auth
`POST /api/auth/register`
```json
{"fullName":"Aarav Sharma","email":"aarav@example.com","password":"StrongPass123"}
```
`POST /api/auth/login`
```json
{"email":"aarav@example.com","password":"StrongPass123"}
```
Send `Authorization: Bearer <token>` on protected routes.

## API routes
- `/api/students` – student CRUD
- `/api/rooms` – room CRUD
- `/api/allocations` – room allocations CRUD
- `/api/payments` – payment records CRUD
- `/api/complaints` – complaint CRUD
- `/api/visitors` – visitor log CRUD
- `/api/leaves` – leave requests CRUD
- `/api/notifications` – notification CRUD
- `GET /api/dashboard` – summary counts (ADMIN/WARDEN)

Each resource supports GET collection, GET `/{id}`, POST, PUT `/{id}`, DELETE `/{id}`. Resource write operations are ADMIN-only; reads are ADMIN/WARDEN.

## Sample payloads
Student:
```json
{"admissionNumber":"HMS-2026-001","fullName":"Aarav Sharma","email":"aarav@example.com","phone":"9876543210","guardianName":"Rajesh Sharma","guardianPhone":"9876501234","course":"B.Tech CSE","studyYear":2,"admissionDate":"2026-07-01"}
```
Room:
```json
{"building":"Block A","roomNumber":"101","capacity":3,"monthlyFee":6500.00,"roomType":"TRIPLE","active":true}
```
Allocation (use existing student and room IDs):
```json
{"student":{"id":1},"room":{"id":1},"startDate":"2026-07-01","active":true}
```

## Production hardening before real deployment
This is a runnable project foundation, not a security-audited production release. The compact CRUD controllers currently accept/return JPA entities. Before handling real student data, replace these with DTOs, enforce student self-access and field-level authorization, add allocation-capacity/date-overlap rules, payment gateway verification/idempotency, audit trails, rate limiting, refresh-token rotation, CORS allow-list, HTTPS, Flyway migrations, backups and monitoring. Change `ddl-auto` to `validate` and use a strong secret manager-provided JWT key. Never use the development JWT secret or default database password in production.
