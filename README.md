<div align="center">

<img src="assets/readme-cover.webp" alt="HotelHub cover" width="100%" />

# HotelHub

**Secure REST API for hotel chains: rooms, bookings, event spaces, amenities and notifications.**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" alt="Spring Security" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/MapStruct-B03A2E?style=for-the-badge" alt="MapStruct" />
</p>

<a href="https://github.com/KhaledAshrafH/HotelHub/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**HotelHub** is a Spring Boot backend for running hotels and hotel chains. It covers chains, hotels, rooms and room types, amenities, room bookings and event-space bookings. Each user role (**Guest**, **Staff**, **Admin**) gets its own capabilities, and access is protected with stateless JWT authentication.

The code follows a layered architecture (controller → service → repository) with DTOs and MapStruct mappers, so entities never leak out of the API.

## ✨ Features

- **Authentication**: register as guest, staff or admin, log in and log out. Tokens are persisted and revoked on logout, and passwords are hashed.
- **Role-based authorisation** with Spring Security and `@PreAuthorize` (for example, only admins manage hotels and users).
- **Hotel chains and hotels**: create, update, search, and a *hotels near me* endpoint.
- **Rooms and room types**: create, list, update and delete, plus price and status updates (`AVAILABLE`, `BOOKED`, `MAINTENANCE`). Only staff of the room's own hotel can change a room.
- **Amenities**: create amenities, assign them to hotels or rooms, and an admin approval flow.
- **Room bookings**: create, view, update and cancel. Guests can list their own bookings.
- **Event spaces**: event-space bookings and attendee management.
- **Notifications**: stored in-app and also sent by **e-mail** (Spring Mail over SMTP). For now every e-mail goes to a fixed test address (`// for test only` in `EmailNotificationServiceImpl`). Switch to the commented-out line above it to e-mail each user.
- **Global exception handling** with domain-specific exceptions (`BookingException`, `RoomNotFoundException`, and others).
- **Interactive API docs** with springdoc / Swagger UI.
- A domain model ready for **payments, discounts, invoices and reviews**.

## 👥 Roles

| Role | Can do |
|---|---|
| **Guest** | Register, search hotels and rooms, book rooms, view, update and cancel own bookings, receive notifications |
| **Staff** | Manage the rooms of their own hotel (update details, price and status, delete), create amenities and assign them to their hotel or rooms, view their hotel's bookings |
| **Admin** | Create, update and delete hotels, list all users and bookings, create amenities and approve them |

## 🔌 API Overview

| Resource | Base path |
|---|---|
| Auth | `/api/v1/auth` (`/register/{guest\|staff\|admin}`, `/login`, `/logout`) |
| Users | `/api/v1/users` |
| Hotel chains | `/api/v1/hotel-chains` |
| Hotels | `/api/v1/hotels` (`/search`, `/search/near-me`, `/{hotelId}/events/...`) |
| Rooms & amenities | `/api/v1/rooms`, `/api/v1/hotels/{hotelId}/rooms`, `/api/v1/amenities` |
| Bookings | `/api/v1/bookings` |
| Notifications | `/api/v1/notifications` |

The full, interactive reference is at **`/swagger-ui/index.html`** once the app is running.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | Java 17 |
| **Framework** | Spring Boot 3.3 (Web, Validation, Mail) |
| **Security** | Spring Security, JWT (jjwt 0.11), Role-based access control |
| **Persistence** | Spring Data JPA, Hibernate, MySQL |
| **Mapping & boilerplate** | MapStruct, Lombok |
| **API docs** | springdoc-openapi (Swagger UI) |
| **Build** | Maven |

## 📁 Project Structure

```text
src/main/java/com/khalouda/hotelhub
├── config/        # security, application & logout configuration
├── controller/    # REST controllers
├── exception/     # custom exceptions + global handler
├── filter/        # JWT authentication filter
├── model/
│   ├── dto/       # request / response DTOs
│   ├── entity/    # JPA entities (Hotel, Room, Booking, EventSpace, Payment, …)
│   ├── enums/     # BookingStatus, RoomStatus, UserRole, …
│   └── mapper/    # MapStruct mappers
├── repository/    # Spring Data JPA repositories
├── service/       # business logic (+ impl/)
└── util/          # JwtTokenUtil
```

## 🚀 Getting Started

### Prerequisites

- JDK 17+
- Maven 3.6+
- MySQL 8

### 1. Clone

```bash
git clone https://github.com/KhaledAshrafH/HotelHub.git
cd HotelHub
```

### 2. Configure

Create a MySQL database called `hotelhub_db`, then set your own credentials in `src/main/resources/application.properties`. Better still, supply them as environment variables:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/hotelhub_db
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

security.jwt.secret-key=${JWT_SECRET}
spring.mail.username=${MAIL_USERNAME}
spring.mail.password=${MAIL_APP_PASSWORD}
```

### 3. Run

```bash
mvn spring-boot:run
```

The API starts on **<http://localhost:8009>**. Swagger UI is at <http://localhost:8009/swagger-ui/index.html>.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
