# UrbanSpace Booking Service

Spring Boot booking microservice for **UrbanSpace**, a cloud-native smart urban resources platform developed as a CMP404 Cloud Computing team project at the American University of Sharjah.

This repository focuses on my main contribution to the project: the **booking service**.

---

## Project Context

UrbanSpace allows users to browse and book smart urban resources such as sports courts, parks, libraries, community centers, and other public spaces.

The full platform was developed as a multi-service system with separate services for authentication, resources, bookings, issues, and user profiles. This repository contains only the booking microservice that I worked on.

---

## My Contributions

- Built REST APIs for booking creation, viewing, updating, and cancellation.
- Implemented authenticated user-scoped booking access so users can only view or modify their own bookings.
- Added active booking and booking history endpoints.
- Enforced booking constraints such as maximum booking duration and daily booking limits.
- Integrated the booking service with the resource service to validate resource existence, availability, and operating hours.
- Implemented conflict detection to prevent overlapping bookings for the same resource.
- Used PostgreSQL advisory locking to reduce double-booking risk during concurrent booking requests.
- Deployed and tested the service as part of the Azure-hosted microservices platform.

---

## Tech Stack

| Category | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot |
| Database | PostgreSQL |
| ORM | Spring Data JPA |
| Security | Spring Security, JWT |
| Inter-Service Communication | RestTemplate |
| Cloud Deployment | Microsoft Azure App Service |
| Build Tool | Maven |

---

## Main Features

- Create a new booking for an authenticated user.
- View all bookings for the current user.
- View active bookings only.
- View booking history.
- Get a specific booking by ID.
- Reschedule an existing booking.
- Cancel an existing booking.
- Validate booking time ranges.
- Reject bookings in the past.
- Enforce resource operating hours.
- Prevent overlapping bookings for the same resource.
- Enforce a maximum booking duration.
- Enforce a maximum total booking time per user per day.

---

## API Endpoints

Base path:

```text
/api/bookings
```

| Method | Endpoint                    | Auth                      | Description                           |
| ------ | --------------------------- | ------------------------- | ------------------------------------- |
| POST   | `/api/bookings`             | Authenticated             | Create a new booking                  |
| GET    | `/api/bookings/my`          | Authenticated             | Get all bookings for the current user |
| GET    | `/api/bookings/my/active`   | Authenticated             | Get active bookings only              |
| GET    | `/api/bookings/my/history`  | Authenticated             | Get past or cancelled bookings        |
| GET    | `/api/bookings/{bookingId}` | Authenticated, owner only | Get a specific booking                |
| PUT    | `/api/bookings/{bookingId}` | Authenticated, owner only | Update/reschedule a booking           |
| DELETE | `/api/bookings/{bookingId}` | Authenticated, owner only | Cancel a booking                      |
| GET    | `/health`                   | Public                    | Health check                          |

---

## Example Request

### Create Booking

```http
POST /api/bookings
Authorization: Bearer <JWT_TOKEN>
Content-Type: application/json
```

```json
{
  "resourceId": 1,
  "startTime": "2026-05-10T09:00:00",
  "endTime": "2026-05-10T10:30:00",
  "subAmenity": "Court A"
}
```

`subAmenity` is optional and can be used when a resource has multiple sub-areas, such as courts, rooms, or sections.

---

## Example Response

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "userId": 42,
  "resourceId": 1,
  "startTime": "2026-05-10T09:00:00",
  "endTime": "2026-05-10T10:30:00",
  "status": "ACTIVE",
  "subAmenity": "Court A",
  "createdAt": "2026-05-03T14:22:00",
  "updatedAt": "2026-05-03T14:22:00"
}
```

---

## Business Rules

| Rule                | Implementation                                                                |
| ------------------- | ----------------------------------------------------------------------------- |
| User ownership      | Users can only access bookings linked to their own authenticated user ID      |
| Booking duration    | A single booking cannot exceed 120 minutes                                    |
| Daily user limit    | A user cannot book more than 240 total minutes per day                        |
| Past bookings       | New bookings cannot start in the past                                         |
| Resource validation | The service checks the resource service before creating or updating a booking |
| Operating hours     | Booking time must be within the resource's opening and closing time           |
| Conflict detection  | Overlapping active bookings for the same resource are rejected                |
| Concurrent requests | PostgreSQL advisory locks are used during booking creation/update             |
| Cancellation        | A booking cannot be cancelled after its start time                            |
| Updating            | Cancelled bookings and already-started bookings cannot be updated             |

---

## Booking Status

The service uses the following booking statuses:

```text
ACTIVE
CANCELLED
COMPLETED
```

Current API behavior:

* New bookings are created as `ACTIVE`.
* Cancelled bookings are marked as `CANCELLED`.
* The booking history endpoint returns cancelled bookings and bookings whose end time has passed.

---

## Inter-Service Communication

The booking service communicates with the resource service before creating or updating a booking.

It validates that:

* the resource exists,
* the resource is available/bookable,
* the requested booking time falls within the resource's operating hours.

The resource service URL is configured using:

```text
RESOURCE_SERVICE_URL
```

The HTTP call is handled in:

```text
src/main/java/COE_Group4/booking/client/ResourceClient.java
```

---

## Database Table

Table name:

```text
bookings
```

| Column        | Type      | Notes                                   |
| ------------- | --------- | --------------------------------------- |
| `id`          | UUID      | Primary key generated by Java           |
| `user_id`     | BIGINT    | Authenticated user who owns the booking |
| `resource_id` | BIGINT    | Resource being booked                   |
| `start_time`  | TIMESTAMP | Booking start time                      |
| `end_time`    | TIMESTAMP | Booking end time                        |
| `status`      | VARCHAR   | ACTIVE, CANCELLED, or COMPLETED         |
| `sub_amenity` | VARCHAR   | Optional sub-area label                 |
| `created_at`  | TIMESTAMP | Creation timestamp                      |
| `updated_at`  | TIMESTAMP | Last update timestamp                   |

---

## Environment Variables

The service expects the following environment variables:

| Variable               | Description                                    |
| ---------------------- | ---------------------------------------------- |
| `DB_URL`               | PostgreSQL JDBC connection string              |
| `DB_USERNAME`          | PostgreSQL username                            |
| `DB_PASSWORD`          | PostgreSQL password                            |
| `JWT_SECRET`           | Shared JWT signing secret used by the platform |
| `RESOURCE_SERVICE_URL` | Base URL of the resource service               |
| `WEBSITES_PORT`        | Azure App Service port, usually `80`           |

Example local environment setup:

```bash
export DB_URL="jdbc:postgresql://localhost:5432/smarturban"
export DB_USERNAME="postgres"
export DB_PASSWORD="your_password"
export JWT_SECRET="your_jwt_secret"
export RESOURCE_SERVICE_URL="http://localhost:8081"
```

For Windows PowerShell:

```powershell
$env:DB_URL="jdbc:postgresql://localhost:5432/smarturban"
$env:DB_USERNAME="postgres"
$env:DB_PASSWORD="your_password"
$env:JWT_SECRET="your_jwt_secret"
$env:RESOURCE_SERVICE_URL="http://localhost:8081"
```

> Do not commit real passwords, JWT secrets, database connection strings, or cloud credentials to GitHub.

---

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/urbanspace-booking-service.git
cd urbanspace-booking-service
```

### 2. Configure environment variables

Set the required environment variables listed above.

The booking service requires a running PostgreSQL database and a reachable resource service.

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

## Build for Deployment

```bash
./mvnw clean package -DskipTests
```

This generates a JAR file in:

```text
target/
```

Example Azure App Service deployment command:

```bash
az webapp deploy \
  --resource-group <resource-group-name> \
  --name <app-service-name> \
  --src-path target/booking-service-0.0.1-SNAPSHOT.jar \
  --type jar
```

---

## Project Structure

```text
src/main/java/COE_Group4/booking/
├── BookingServiceApplication.java
├── client/
│   └── ResourceClient.java
├── config/
│   └── CorsConfig.java
├── controller/
│   ├── BookingController.java
│   └── HealthController.java
├── dto/
│   ├── BookingResponse.java
│   ├── CreateBookingRequest.java
│   ├── ErrorResponse.java
│   ├── ResourceDto.java
│   └── UpdateBookingRequest.java
├── entity/
│   ├── Booking.java
│   └── BookingStatus.java
├── exception/
│   └── BookingExceptionHandler.java
├── repository/
│   └── BookingRepository.java
├── security/
│   ├── JwtAuthFilter.java
│   ├── JwtService.java
│   ├── SecurityConfig.java
│   └── UserContext.java
└── service/
    └── BookingService.java
```

---

## Key Implementation Details

### User-Scoped Access

The service extracts the authenticated user ID from the JWT using `UserContext`. Booking operations are filtered by both booking ID and user ID, preventing users from accessing or modifying another user's bookings.

### Conflict Detection

The repository checks for overlapping active bookings using this condition:

```text
requestedStart < existingEnd AND requestedEnd > existingStart
```

This prevents two active bookings from using the same resource during overlapping time windows.

### PostgreSQL Advisory Locking

During booking creation and update, the service uses a PostgreSQL advisory transaction lock based on the resource ID. This helps protect against concurrent requests creating conflicting bookings at the same time.

### Operating Hours Validation

The service validates booking times against the resource's opening and closing hours. It also supports overnight operating windows where the closing time is after midnight.

---

## Notes

This repository represents my booking-service contribution from a larger team-based cloud computing project.

The full platform included other services such as authentication, resource management, issue reporting, user profiles, and a React frontend. Those components are not included in this repository because this repo is focused on the part I implemented.

Sensitive credentials, deployment secrets, and environment-specific configuration values are intentionally excluded.

---

## Future Improvements

Possible improvements include:

* Add unit and integration tests for booking validation rules.
* Replace `RestTemplate` with `WebClient` for newer Spring applications.
* Add OpenAPI/Swagger documentation.
* Add Docker support for easier local setup.
* Add admin/provider booking analytics.
* Add scheduled status updates for completed bookings.
* Add more detailed logging and monitoring for production deployment.

---

## Author

**Alaa Shammout**
Computer Engineering Graduate
American University of Sharjah
