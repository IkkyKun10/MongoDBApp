<div align="center">

# 📝 MongoApp Spring Boot

**A stateless, JWT-authenticated Notes REST API built with Kotlin, Spring Boot, and MongoDB.**

[![Kotlin](https://img.shields.io/badge/Kotlin-1.9.25-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![MongoDB](https://img.shields.io/badge/MongoDB-Document%20DB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://adoptium.net/)
[![JWT](https://img.shields.io/badge/Auth-JWT%20%2B%20Refresh%20Rotation-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)

[Features](#-features) •
[Architecture](#-authentication-flow) •
[Getting Started](#-getting-started) •
[API Reference](#-api-reference) •
[Database Schema](#-database-collections)

</div>

---

## ✨ Features

- **🔐 Stateless JWT Authentication** — Secured with Spring Security (`SessionCreationPolicy.STATELESS`) and custom `JwtAuthFilter` using HMAC-SHA256 (`jjwt`).
- **🔄 Refresh Token Rotation & Hashing** — Refresh tokens are SHA-256 hashed before being stored in MongoDB and rotated on every `/auth/refresh` call.
- **⏳ Automatic Token Cleanup (TTL)** — MongoDB `auto-index-creation` automatically expires stale refresh tokens via `@Indexed(expireAfter = "0s")` on `expiredAt`.
- **🛡️ Secure Password Storage & Validation** — Passwords are encoded using `BCryptPasswordEncoder` and validated against strong complexity rules.
- **🗒️ Owner-Scoped Notes CRUD** — Create, update (upsert by `id`), list, and delete notes strictly scoped to the authenticated user's `ObjectId`.
- **⚠️ Global Validation Handling** — Consistent `400 Bad Request` JSON error responses via `@RestControllerAdvice`.

---

## 🛠️ Tech Stack

| Category | Technology |
| :--- | :--- |
| **Language** | Kotlin `1.9.25` (JVM `17`) |
| **Framework** | Spring Boot `3.4.4` (Web, Security, Validation) |
| **Database** | MongoDB (`spring-boot-starter-data-mongodb` & reactive extensions) |
| **Authentication** | JJWT `0.12.6` (HS256 Access & Refresh Tokens), BCrypt |
| **Build Tool** | Gradle (Kotlin DSL) |

---

## 🔄 Authentication Flow

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Auth as AuthController (/auth)
    participant NoteCtrl as NoteController (/note)
    participant DB as MongoDB

    Client->>Auth: POST /auth/register (email, password)
    Auth->>DB: Save User (BCrypt hashed password)
    Auth-->>Client: 200 OK

    Client->>Auth: POST /auth/login (email, password)
    Auth->>DB: Verify credentials & store SHA-256 hashed refreshToken
    Auth-->>Client: 200 OK { accessToken (15m), refreshToken (30d) }

    Client->>NoteCtrl: GET /note (Authorization: Bearer <accessToken>)
    NoteCtrl->>DB: Query notes by ownerId from SecurityContext
    NoteCtrl-->>Client: 200 OK [ NoteResponse, ... ]

    Client->>Auth: POST /auth/refresh { refreshToken }
    Auth->>DB: Validate, delete old refreshToken & store new hashed token
    Auth-->>Client: 200 OK { new accessToken, new refreshToken }
```

---

## 📁 Project Structure

```text
MongoDBApp/
├── build.gradle.kts
├── settings.gradle.kts
└── src/
    ├── main/
    │   ├── kotlin/com/riezki/mongoapp_springboot/
    │   │   ├── MongoappSpringbootApplication.kt
    │   │   ├── controllers/
    │   │   │   ├── AuthController.kt            # /auth/register, /auth/login, /auth/refresh
    │   │   │   ├── NoteController.kt            # /note CRUD endpoints
    │   │   │   ├── GlobalValidationHandler.kt   # @RestControllerAdvice for validation errors
    │   │   │   └── model/SuccessDto.kt
    │   │   ├── database/
    │   │   │   ├── model/                       # User, Note, RefreshToken documents
    │   │   │   └── repository/                  # Spring Data MongoDB repositories
    │   │   └── security/
    │   │       ├── SecurityConfig.kt            # Stateless filter chain & route rules
    │   │       ├── JwtAuthFilter.kt             # Bearer token extraction & SecurityContext
    │   │       ├── JwtService.kt                # Token generation & verification
    │   │       ├── AuthService.kt               # Auth business logic & token rotation
    │   │       └── HashEncoder.kt               # BCrypt wrapper
    │   └── resources/
    │       └── application.properties
    └── test/
        └── kotlin/com/riezki/mongoapp_springboot/
            └── MongoappSpringbootApplicationTests.kt
```

---

## 🚀 Getting Started

### Prerequisites

- **Java Development Kit (JDK) 17** or higher
- **MongoDB** instance (local server or [MongoDB Atlas](https://www.mongodb.com/atlas))

### Environment Variables

The application reads configuration from environment variables in [`application.properties`](src/main/resources/application.properties):

| Variable | Description | Example |
| :--- | :--- | :--- |
| `MONGO_DB_ENTRY` | MongoDB connection URI | `mongodb://localhost:27017/mongoapp` |
| `JWTKEY_SECRET` | Base64-encoded secret key for HMAC-SHA256 signing (minimum 256 bits / 32 bytes) | *(generated below)* |

#### Generating a `JWTKEY_SECRET`

Run the following command to generate a secure 256-bit Base64-encoded secret:

```bash
openssl rand -base64 32
```

### Installation & Running

1. **Clone the repository**

   ```bash
   git clone https://github.com/IkkyKun10/MongoDBApp.git
   cd MongoDBApp
   ```

2. **Export environment variables**

   ```bash
   export MONGO_DB_ENTRY="mongodb://localhost:27017/mongoapp"
   export JWTKEY_SECRET="$(openssl rand -base64 32)"
   ```

3. **Run the application**

   ```bash
   ./gradlew bootRun
   ```

   The server will start on `http://localhost:8080`.

4. **Run tests**

   ```bash
   ./gradlew test
   ```

---

## 📡 API Reference

### Endpoints Overview

| Method | Endpoint | Auth Required | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/auth/register` | ❌ | Register a new user account |
| `POST` | `/auth/login` | ❌ | Authenticate and receive access & refresh tokens |
| `POST` | `/auth/refresh` | ❌ | Rotate refresh token and issue a new token pair |
| `POST` | `/note` | ✅ | Create a new note or update an existing note (if `id` is provided) |
| `GET` | `/note` | ✅ | Retrieve all notes belonging to the authenticated user |
| `DELETE` | `/note/{id}` | ✅ | Delete a note by ID (must be owned by the authenticated user) |

> **Note:** Protected endpoints require the header `Authorization: Bearer <accessToken>`. Access tokens expire after **15 minutes**, and refresh tokens expire after **30 days**.

### Authentication Endpoints

<details>
<summary><code>POST /auth/register</code> — Register a new user</summary>

**Validation Rules:**
- `email`: Must be a valid email format.
- `password`: Minimum 9 characters, must include at least 1 uppercase letter, 1 lowercase letter, 1 digit, and 1 special character (`@$!%*?&`).

```bash
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "Password1!"
  }'
```

**Responses:**
- `200 OK` — User registered successfully.
- `400 Bad Request` — Validation error:
  ```json
  {
    "errors": [
      "Password harus memiliki minimal 9 karakter, 1 huruf besar, 1 huruf kecil, 1 angka dan 1 karakter spesial"
    ]
  }
  ```
- `409 Conflict` — Email already exists.

</details>

<details>
<summary><code>POST /auth/login</code> — Login & obtain JWT token pair</summary>

```bash
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "Password1!"
  }'
```

**Response (`200 OK`):**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiJ9..."
}
```

</details>

<details>
<summary><code>POST /auth/refresh</code> — Refresh access token</summary>

Rotates the refresh token (invalidates the old token in MongoDB and issues a fresh pair).

```bash
curl -X POST http://localhost:8080/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{
    "refreshToken": "eyJhbGciOiJIUzI1NiJ9..."
  }'
```

**Response (`200 OK`):**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiJ9..."
}
```

- `401 Unauthorized` — Invalid or expired refresh token.

</details>

### Note Endpoints

<details>
<summary><code>POST /note</code> — Create or update a note</summary>

Omit `id` (or set to `null`) to create a new note, or pass an existing `id` to update it. `title` must not be blank.

```bash
curl -X POST http://localhost:8080/note \
  -H "Authorization: Bearer <accessToken>" \
  -H "Content-Type: application/json" \
  -d '{
    "id": null,
    "title": "Project Ideas",
    "content": "Build a Kotlin + MongoDB notes API",
    "color": 4294951175
  }'
```

**Response (`200 OK`):**
```json
{
  "id": "674f1c2e8b4e2a1f9c0d1234",
  "title": "Project Ideas",
  "content": "Build a Kotlin + MongoDB notes API",
  "color": 4294951175,
  "createAt": "2026-12-05T12:00:00Z"
}
```

</details>

<details>
<summary><code>GET /note</code> — Get all notes for current user</summary>

```bash
curl -X GET http://localhost:8080/note \
  -H "Authorization: Bearer <accessToken>"
```

**Response (`200 OK`):**
```json
[
  {
    "id": "674f1c2e8b4e2a1f9c0d1234",
    "title": "Project Ideas",
    "content": "Build a Kotlin + MongoDB notes API",
    "color": 4294951175,
    "createAt": "2026-12-05T12:00:00Z"
  }
]
```

</details>

<details>
<summary><code>DELETE /note/{id}</code> — Delete a note by ID</summary>

```bash
curl -X DELETE http://localhost:8080/note/674f1c2e8b4e2a1f9c0d1234 \
  -H "Authorization: Bearer <accessToken>"
```

**Response (`200 OK`):**
```json
{
  "message": "Note deleted successfully"
}
```

- `404 Not Found` — Note does not exist or belongs to another user.

</details>

---

## 🗄️ Database Collections

| Collection | Model | Key Fields |
| :--- | :--- | :--- |
| `users` | [`User`](src/main/kotlin/com/riezki/mongoapp_springboot/database/model/User.kt) | `id`, `email`, `hashedPassword` |
| `note` | [`Note`](src/main/kotlin/com/riezki/mongoapp_springboot/database/model/Note.kt) | `id`, `title`, `content`, `color`, `createAt`, `ownerId` |
| `refresh_token` | [`RefreshToken`](src/main/kotlin/com/riezki/mongoapp_springboot/database/model/RefreshToken.kt) | `userId`, `hashedToken`, `expiredAt` *(TTL indexed)*, `createAt` |
