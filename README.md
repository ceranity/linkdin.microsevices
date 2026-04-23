#Event Based Social Platform Backend

A Spring Boot microservices backend for a LinkedIn-style application with authentication, posts, connections, and notifications.

## Tech Stack

- Java 21
- Spring Boot 3.3.x
- Spring Cloud (Eureka, Gateway, OpenFeign)
- Spring Data JPA (PostgreSQL)
- Spring Data Neo4j
- Apache Kafka
- JWT authentication (JJWT)

## Project Structure

- `discovery-server` → Eureka service registry
- `api-gateway` → single entry point + JWT validation
- `user-service` → signup/login + JWT generation
- `posts-service` → create/read posts + like/unlike
- `connections-service` → connection requests/accept/reject (graph in Neo4j)
- `notification-service` → consumes Kafka events and stores notifications

## Architecture Overview

1. Clients call `api-gateway` on port `8080`.
2. Public auth routes are forwarded to `user-service`.
3. Protected routes (`posts`, `connections`) require `Authorization: Bearer <token>`.
4. Gateway validates JWT and injects `X-User-Id` header.
5. Downstream services read `X-User-Id` via `UserInterceptor`.
6. Posts and connections publish Kafka events.
7. Notification service consumes those events and persists notifications.

## Service Ports and Context Paths

| Service | Port | Context Path | Notes |
|---|---:|---|---|
| discovery-server | 8761 | - | Eureka server |
| api-gateway | 8080 | - | Routes under `/api/v1/**` |
| user-service | 9020 | `/users` | PostgreSQL (`usersDB`) |
| posts-service | 9010 | `/posts` | PostgreSQL (`postsDB`), Kafka producer |
| connections-service | 9030 | `/connections` | Neo4j, Kafka producer |
| notification-service | 9040 | `/notifications` | PostgreSQL (`notificationDB`), Kafka consumer |

## Gateway Routes

Configured in `api-gateway/src/main/resources/application.yml`:

- `/api/v1/users/**` → `USER-SERVICE` (no custom auth filter)
- `/api/v1/posts/**` → `POSTS-SERVICE` + `AuthenticationFilter`
- `/api/v1/connections/**` → `CONNECTIONS-SERVICE` + `AuthenticationFilter`

`StripPrefix=2` is applied, so:
- `/api/v1/users/auth/signup` becomes `/users/auth/signup` in `user-service`
- `/api/v1/posts/core` becomes `/posts/core` in `posts-service`

## APIs (through API Gateway)

Base URL: `http://localhost:8080`

### Auth (User Service)

- `POST /api/v1/users/auth/signup`
- `POST /api/v1/users/auth/login`

Request bodies:

```json
// signup
{
  "name": "Pratik",
  "email": "pratik@example.com",
  "password": "secret123"
}
```

```json
// login
{
  "email": "pratik@example.com",
  "password": "secret123"
}
```

### Posts (Protected)

- `POST /api/v1/posts/core`
- `GET /api/v1/posts/core/{postId}`
- `GET /api/v1/posts/core/users/{userId}/allPosts`
- `POST /api/v1/posts/likes/{postId}`
- `DELETE /api/v1/posts/likes/{postId}`

Create post body:

```json
{
  "content": "My first post"
}
```

### Connections (Protected)

- `GET /api/v1/connections/core/first-degree`
- `POST /api/v1/connections/core/request/{userId}`
- `POST /api/v1/connections/core/accept/{userId}`
- `POST /api/v1/connections/core/reject/{userId}`

## Kafka Topics

Producers:
- `posts-service`: `post-created-topic`, `post-liked-topic`
- `connections-service`: `send-connection-request-topic`, `accept-connection-request-topic`

Consumers:
- `notification-service` listens on all 4 topics and saves notifications.

## Local Prerequisites

Install and run:

- JDK 21
- Maven 3.9+
- PostgreSQL
- Neo4j (Bolt on `localhost:7687`)
- Kafka (on `localhost:9092`)

## Configuration Notes

Default config files are in each service under `src/main/resources`.

Before running, update DB credentials in:
- `user-service/src/main/resources/application.properties`
- `posts-service/src/main/resources/application.properties`
- `notification-service/src/main/resources/application.properties`

Neo4j credentials are in:
- `connections-service/src/main/resources/application.properties`

JWT secret is configured in:
- `api-gateway/src/main/resources/application.yml`
- `user-service/src/main/resources/application.properties`

Use the same secret value in both places.

## Run Order

Start services in this sequence:

1. `discovery-server`
2. `api-gateway`
3. `user-service`
4. `connections-service`
5. `posts-service`
6. `notification-service`

Each service can be started with Maven Wrapper:

```bash
cd <service-folder>
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
cd <service-folder>
.\mvnw.cmd spring-boot:run
```

## Quick Smoke Test

1. Signup user A and user B.
2. Login as user A and store returned JWT.
3. Call protected endpoints with header:

```http
Authorization: Bearer <JWT>
```

4. Create a post and like it.
5. Send and accept connection requests.
6. Verify records in `notificationDB` for generated notifications.

## Notes

- `notification-service` currently processes events and persists data; no REST controller is exposed for fetching notifications.
- Most microservices include basic `*ApplicationTests` context-load tests.
