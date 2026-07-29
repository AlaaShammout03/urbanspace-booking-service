# UrbanSpace Booking Service

Spring Boot booking microservice for **UrbanSpace**, a cloud-native smart urban resources platform developed as a CMP404 Cloud Computing team project at the American University of Sharjah.

This repository focuses on my main contribution to the project: the **booking service**.

Live App: smarturbanresources.netlify.app
---

## Overview

UrbanSpace allows users to browse and book smart urban resources such as sports courts, parks, libraries, community centers, and other public spaces.

The full platform included multiple services for authentication, resources, bookings, issues, user profiles, and a React frontend. This repository contains only the booking microservice.

---

## My Contributions

- Built REST APIs for creating, viewing, updating, and cancelling bookings.
- Implemented authenticated user-based access so users can only manage their own bookings.
- Added endpoints for active bookings and booking history.
- Enforced booking rules such as maximum booking duration and daily booking limits.
- Integrated the booking service with the resource service to validate resource availability and operating hours.
- Implemented conflict detection to prevent overlapping bookings.
- Used PostgreSQL advisory locking to reduce double-booking risk during concurrent requests.
- Deployed and tested the service as part of the Azure-hosted platform.

---

## Tech Stack

| Category | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot |
| Database | PostgreSQL |
| ORM | Spring Data JPA |
| Security | Spring Security, JWT |
| Communication | REST APIs, RestTemplate |
| Cloud | Microsoft Azure App Service |
| Build Tool | Maven |

---

## Main Features

- Create a new booking.
- View all bookings for the current user.
- View active bookings.
- View booking history.
- Get a booking by ID.
- Update or reschedule a booking.
- Cancel a booking.
- Validate booking time ranges.
- Prevent past bookings.
- Check resource availability and operating hours.
- Prevent overlapping bookings for the same resource.
- Apply maximum booking duration and daily booking limits.

---

## API Endpoints

Base path:

```text
/api/bookings
```

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/bookings` | Create a new booking |
| GET | `/api/bookings/my` | Get all bookings for the current user |
| GET | `/api/bookings/my/active` | Get active bookings |
| GET | `/api/bookings/my/history` | Get booking history |
| GET | `/api/bookings/{bookingId}` | Get a specific booking |
| PUT | `/api/bookings/{bookingId}` | Update a booking |
| DELETE | `/api/bookings/{bookingId}` | Cancel a booking |
| GET | `/health` | Health check |

---

## Example Request

```http
POST /api/bookings
Authorization: Bearer <JWT_TOKEN>
Content-Type: application/json
```

```json
{
  "resourceId": 1,
  "startTime": "2026-06-10T09:00:00",
  "endTime": "2026-06-10T10:30:00",
  "subAmenity": "Court A"
}
```

---

## Example Response

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "userId": 42,
  "resourceId": 1,
  "startTime": "2026-06-10T09:00:00",
  "endTime": "2026-06-10T10:30:00",
  "status": "ACTIVE",
  "subAmenity": "Court A",
  "createdAt": "2026-06-03T14:22:00",
  "updatedAt": "2026-06-03T14:22:00"
}
```

---

## Business Rules

| Rule | Description |
|---|---|
| User ownership | Users can only access their own bookings |
| Booking duration | A single booking cannot exceed 120 minutes |
| Daily booking limit | A user cannot book more than 240 minutes per day |
| Past bookings | Bookings cannot start in the past |
| Resource validation | The resource must exist and be available |
| Operating hours | Booking time must be within the resource opening and closing time |
| Conflict detection | Overlapping active bookings for the same resource are rejected |
| Concurrency control | PostgreSQL advisory locks are used during booking creation and update |
| Cancellation | A booking cannot be cancelled after its start time |
| Updating | Cancelled or already-started bookings cannot be updated |

---

## Booking Statuses

```text
ACTIVE
CANCELLED
COMPLETED
```

New bookings are created as `ACTIVE`. Cancelled bookings are marked as `CANCELLED`. Booking history includes cancelled bookings and bookings whose end time has passed.

---

## Inter-Service Communication

The booking service communicates with the resource service before creating or updating a booking.

It checks that:

- the resource exists,
- the resource is available,
- and the requested booking time is within the resource's operating hours.

The resource service URL is configured using the `RESOURCE_SERVICE_URL` environment variable.

---

## Environment Variables

The service is configured using environment variables.

| Variable | Description |
|---|---|
| `DB_URL` | PostgreSQL JDBC connection string |
| `DB_USERNAME` | PostgreSQL username |
| `DB_PASSWORD` | PostgreSQL password |
| `JWT_SECRET` | JWT signing secret |
| `RESOURCE_SERVICE_URL` | Base URL of the resource service |
| `CORS_ALLOWED_ORIGINS` | Allowed frontend origins for CORS |
| `WEBSITES_PORT` | Azure App Service port |

Example configuration:

```text
DB_URL=jdbc:postgresql://localhost:5432/smarturban
DB_USERNAME=postgres
DB_PASSWORD=<your-database-password>
JWT_SECRET=<your-jwt-secret>
RESOURCE_SERVICE_URL=http://localhost:8081
CORS_ALLOWED_ORIGINS=http://localhost:5173
```

> Do not commit real passwords, JWT secrets, database connection strings, or cloud credentials to GitHub.

---

## Local Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd urbanspace-booking-service
```

### 2. Configure environment variables

Set the required environment variables listed above using your terminal, IDE, or deployment environment.

The service requires:

- a running PostgreSQL database,
- a valid JWT secret,
- and a reachable resource service.

### 3. Build the project

```bash
./mvnw clean package
```

On Windows:

```powershell
.\mvnw.cmd clean package
```

### 4. Run the service

```bash
./mvnw spring-boot:run
```

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

By default, the service runs on:

```text
http://localhost:8082
```

Health check:

```text
http://localhost:8082/health
```

Expected response:

```json
{
  "status": "UP",
  "service": "booking-service"
}
```

---

## Deployment

This service was deployed and tested on **Microsoft Azure App Service** as part of the complete UrbanSpace cloud platform.

Example deployment command:

```bash
az webapp deploy \
  --resource-group <resource-group-name> \
  --name <app-service-name> \
  --src-path target/booking-service-0.0.1-SNAPSHOT.jar \
  --type jar
```

Sensitive deployment values are not included in this repository.

---

## Project Structure

```text
src/main/java/COE_Group4/booking/
├── client/
│   └── ResourceClient.java
├── config/
│   └── CorsConfig.java
├── controller/
│   ├── BookingController.java
│   └── HealthController.java
├── dto/
├── entity/
├── exception/
├── repository/
├── security/
└── service/
    └── BookingService.java
```

---

## Key Implementation Details

### User-Scoped Access

The service extracts the authenticated user ID from the JWT and uses it to make sure users can only access or modify their own bookings.

### Conflict Detection

The service rejects overlapping active bookings for the same resource using the following logic:

```text
requestedStart < existingEnd AND requestedEnd > existingStart
```

### PostgreSQL Advisory Locking

PostgreSQL advisory locks are used during booking creation and update to reduce the risk of double-booking when multiple users try to book the same resource at the same time.

### Operating Hours Validation

The service validates that booking times fall within the selected resource's opening and closing hours.

---

## Future Improvements

- Add unit and integration tests.
- Add Swagger/OpenAPI documentation.
- Add Docker support for easier local setup.
- Add provider/admin booking analytics.
- Improve logging and monitoring.
- Replace `RestTemplate` with `WebClient` in future versions.

---

## Project Note

This was a team-based cloud computing project. This repository focuses only on my booking-service contribution. Other services, such as authentication, resources, issues, profiles, and frontend, are not included here.
Extracted from the team repository; full commit history lives there: "https://github.com/ahmedgheyas72/Smart-Urban-Resources-Platform/tree/main"

---

## Author

**Alaa Shammout**  
Computer Engineering  
American University of Sharjah
