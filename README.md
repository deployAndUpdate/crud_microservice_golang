# crud_microservice_golang

![Go](https://img.shields.io/badge/Go-1.24-00ADD8?logo=go&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-008ECF)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)

REST service for users and orders in Go: JWT auth, PostgreSQL via GORM, and an `order.created` domain event over Redis Pub/Sub.
This was my first Go service; it is kept as a reference for the basic layout of a Gin API.

## Run

```bash
docker compose up --build    # API on :8080, hot reload with air
```

Set `JWT_SECRET` in the `api` service environment before using auth endpoints.

## API

| Method | Path | Auth |
|--------|------|------|
| GET | `/ping` | — |
| POST | `/register`, `/login` | — |
| GET, POST | `/users` | — |
| GET, PUT, DELETE | `/users/:id` | — |
| GET, POST | `/orders` | JWT |
| GET, PUT, DELETE | `/orders/:id` | JWT |
| GET | `/users/:id/orders` | JWT |

## Structure

```
cmd/main.go                 wiring: DB, migrations, seed, Redis, routes
internal/handlers/          auth and order handlers
internal/routes/            user routes
internal/middleware/jwt.go  JWT validation
internal/repository/        GORM data access
internal/events/orders/     OrderCreated publisher + listener (Redis Pub/Sub)
internal/models/            User, Product, Order, OrderItem
internal/seed/              demo data
```

## Known limitations

- Redis Pub/Sub is fire-and-forget: an event is lost if no listener is connected. A production version would use a transactional outbox with a durable broker — see [ffmpeg_platform](https://github.com/deployAndUpdate/ffmpeg_platform), where this is implemented.
- `/users` endpoints are not protected by JWT.
- No tests yet.
