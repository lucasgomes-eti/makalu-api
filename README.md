<h1 align="center">Makalu · API</h1>

<p align="center">
  <b>The REST API behind a food delivery platform: geospatial store search, JWT auth, server-driven menus, immutable orders and real-time order events.</b>
</p>

<p align="center">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-2.3-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-4-6DB33F?logo=springboot&logoColor=white">
  <img alt="Java" src="https://img.shields.io/badge/JDK-21-ED8B00?logo=openjdk&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-PostGIS-4169E1?logo=postgresql&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-multi--stage-2496ED?logo=docker&logoColor=white">
</p>

---

## Overview

Makalu is a food delivery platform made of three projects that I designed and built end to end.
This repository is the **API**: the single source of truth that the customer app and the store
back office both talk to.

| Project                                                            | Role                             | Stack                                                |
|--------------------------------------------------------------------|----------------------------------|------------------------------------------------------|
| [makalu-android](https://github.com/lucasgomes-eti/makalu-android) | Customer app                     | Kotlin, Jetpack Compose, Ktor, Koin, Coroutines/Flow |
| **makalu-api** _(this repo)_                                       | REST API, single source of truth | Kotlin, Spring Boot 4, PostgreSQL + PostGIS, Flyway  |
| [makalu-web](https://github.com/lucasgomes-eti/makalu-web)         | Back office for store owners     | Next.js 16, React 19, TypeScript, MUI 7              |

```mermaid
flowchart LR
    A["📱 makalu-android<br/>customer"] -- REST + JWT --> API["⚙️ makalu-api<br/>Spring Boot"]
    W["🖥️ makalu-web<br/>store owner"] -- REST + JWT --> API
    API --> DB[("PostgreSQL<br/>+ PostGIS")]
    API -- publishes order events --> MQ["📡 MQTT broker<br/>(self-hosted Emitter)"]
    MQ -- live status --> A
    MQ -- live orders --> W
```

The store owner sets up menus in the web back office. The customer orders from the app. The API
validates and stores everything, and publishes every order change so both sides see it in real
time.

---

## Tech stack

| Area               | Technologies                                                                                |
|--------------------|---------------------------------------------------------------------------------------------|
| **Language**       | Kotlin 2.3 on JDK 21                                                                        |
| **Framework**      | Spring Boot 4: Web MVC, Data JPA, Validation, Security, Scheduling, application events      |
| **Database**       | PostgreSQL with PostGIS, Hibernate Spatial and JTS for geometry types                       |
| **Migrations**     | Flyway, with versioned SQL migrations                                                        |
| **Auth**           | Spring Security (stateless), JJWT (HS256), BCrypt                                           |
| **Realtime**       | MQTT 3.1.1 (HiveMQ client) to a self-hosted [Emitter](https://github.com/emitter-io/emitter) broker |
| **Cryptography**   | FF3 format-preserving encryption for order numbers                                          |
| **Observability**  | Micrometer metrics                                                                          |
| **Testing**        | JUnit 5, Spring MockMvc, Testcontainers (PostGIS and Emitter containers)                    |
| **Delivery**       | Multi-stage Docker build, deployed on Railway                                               |

---

## Architecture

### Package by feature

The code is organised by business capability rather than by technical layer. Each feature
package holds its own controller, service, repository, entities, DTOs, mapper and errors, so
everything about one concept sits in one place:

```
eti.lucasgomes.makalu
├── config/          Spring Security, CORS
├── features/
│   ├── auth/        register, login, refresh, JWT filter
│   ├── address/     the customer's delivery address
│   ├── stores/      stores, categories, geospatial search
│   ├── menu/        menu items and their configurations
│   ├── cart/        one cart per customer and store
│   ├── orders/      order creation, snapshots, status lifecycle
│   ├── realtime/    order events and channel keys over MQTT
│   ├── profile/     the signed-in user
│   └── status/      health endpoint
└── shared/          error model, exception handling, image upload, custom validators
```

Inside a feature, the flow is always the same: **controller → service → repository**, with a
mapper translating between JPA entities and request/response DTOs. Entities never leave the
service layer.

### One error contract for every client

Every failure, whether a validation error, a missing resource, an auth problem or an unexpected
exception, goes through one `@RestControllerAdvice` and comes back in the same shape:

```json
{
  "http_code": 400,
  "message": "Request object has validation errors.",
  "internal_code": "MK-003",
  "field_errors": [
    { "field": "email", "message": "Email is unavailable." }
  ]
}
```

- **`internal_code`** is a stable code per error (`MK-1xx` auth, `MK-7xx` orders, `MK-801`
  realtime, and so on). Clients branch on it instead of parsing messages.
- **`field_errors`** come from Bean Validation, including custom constraints such as
  `@EmailAvailable` and `@PhoneNumberAvailable` that check the database while the request is
  validated. Both clients map them straight onto the matching input fields: the Android app
  through its `TextFieldErrorsAssignable` UI state, the web app through `toApiError`.

### Decoupling with application events

Side effects run in event listeners instead of being chained inside services:

- An uploaded image publishes an event, and an `@Async` listener binds it to the store, menu item
  or user. Another listener deletes a user's previous profile pictures.
- Order changes publish an `OrderChangedEvent`, which the realtime module sends to the broker
  **only after the database transaction commits** (`@TransactionalEventListener(AFTER_COMMIT)`).
  A rolled-back order never produces a ghost notification.

---

## Features

### 🗺️ Geospatial store search

Customers only see stores that can deliver to them: those within **10 km of their delivery
address**. Store and address coordinates are stored with **PostGIS**, and the search runs in the
database:

```sql
SELECT * FROM stores
WHERE ST_DWithin(location::geography, ST_SetSRID(ST_MakePoint(:lng, :lat), 4326)::geography, :meters)
```

Casting to `geography` makes PostGIS measure **real distances in meters on the Earth's surface**
instead of flat degrees, so 10 km means 10 km anywhere in the world. Search can also be filtered
by store categories.

`PostGIS` · `ST_DWithin` · `Hibernate Spatial` · `JTS`

---

### 🔐 JWT authentication with refresh token rotation

The API is **stateless**: a Spring Security filter validates the bearer token on every request,
and no server session exists.

- Login returns a short-lived **access token** (24 hours) and a **refresh token** (15 days), both
  HS256-signed JWTs with a `type` claim, so one can never be used as the other.
- Refresh tokens are **single use**. Each refresh deletes the old token and issues a new pair, so
  a leaked refresh token stops working as soon as the real client refreshes.
- Refresh tokens are stored as **SHA-256 hashes**, never in plain text, and passwords are hashed
  with **BCrypt**.
- A nightly scheduled job deletes expired refresh tokens.

Both clients rely on this to refresh sessions silently: the Android app with the Ktor Auth plugin,
the web app with an Axios interceptor.

`Spring Security` · `JJWT` · `BCrypt` · `SHA-256` · `@Scheduled`

---

### 🍔 Server-driven menus

A menu item is more than a name and a price. Store owners attach **configuration groups** to it,
each with a type and a list of priced options:

| Type              | Example                         |
|-------------------|---------------------------------|
| `SINGLE_CHOICE`   | Size: small, medium, large      |
| `MULTIPLE_CHOICE` | Toppings: bacon, onion, cheddar |
| `QUANTITY`        | Extra cheese ×2                 |

The configurations are stored in a normalised relational schema, and the Android app renders its
ordering screen from them at runtime. Stores change what customers can choose without an app
release. Images for stores (logo and cover), menu items and profiles are uploaded as multipart
files (up to 5 MB), validated, stored on disk and served through a public image endpoint.

`JPA relationships` · `Multipart upload` · `Bean Validation`

---

### 🛒 Per-store carts

Each customer has **at most one cart per store**, enforced by a unique constraint on
`(owner, store)`. Carts from different stores never mix, and a cart survives app restarts and
device changes. Each cart item keeps its chosen configuration options and an optional note. A
nightly job removes carts that haven't been touched for 48 hours.

`Unique constraints` · `@Scheduled` cleanup

---

### 🧾 Immutable orders with human-friendly order numbers

Placing an order is one transaction: the cart is validated (it must belong to the caller and not
be empty, and a delivery address is required), turned into an order, then deleted.

- **Snapshots.** The order doesn't point at live menu data. It **copies** what it depends on:
  store name, item names, categories, prices, chosen options with their extra prices, delivery
  fee and delivery address. A store that later renames an item or raises a price never rewrites
  history, and past orders always show what the customer paid for.
- **Order numbers.** Each order gets a **6-digit order number** that a customer can read out at
  the counter. It is produced with **FF3 format-preserving encryption**, which turns a 6-digit
  input into another 6-digit value under a secret key and tweak. The number stays short and
  numeric, and it doesn't expose sequential database IDs or how many orders a store receives.
- **Status lifecycle.** Statuses follow a state machine defined on the enum itself:
  `PENDING → ACCEPTED → IN_ROUTE → FINISHED`, with `CANCELLED` reachable until the order is
  finished. Any other move is refused with a specific error code.

`@Transactional` · `FF3 (format-preserving encryption)` · `State machine`

---

### 📡 Real-time order events

Every created order and every status change is pushed to the clients over **MQTT**, through a
self-hosted [Emitter](https://github.com/emitter-io/emitter) broker:

| Channel                          | Subscriber                   |
|----------------------------------|------------------------------|
| `makalu/store/{storeId}/orders/` | the store owner's web board  |
| `makalu/order/{orderId}/`        | the customer who placed it   |

- **Scoped, read-only keys.** Clients never get broker credentials. They ask the API for a key
  that can only **read** one exact channel and expires after 24 hours. The API checks that the
  caller placed the order or owns the store, and answers `404` otherwise, the same as for an
  order that doesn't exist. Only the API can publish.
- **Published after commit.** Events go out once the transaction has committed, so clients never
  hear about data they can't read yet.
- **Never in the way.** Publishing never blocks or fails a request. If the broker is down, the
  failure is logged and counted, the credentials endpoint answers `503` (`MK-801`), and clients
  keep working over REST. The broker connection reconnects on its own with backoff (1 s up to
  30 s), including when the broker is down at startup.
- **Hints, not data.** An event carries only IDs, the status and a timestamp, with no personal
  data. Clients use it to update what they show and refetch over REST when they need more.
- **Observable.** Micrometer exposes whether the API is connected to the broker and how many
  publishes have failed.

`HiveMQ MQTT client` · `Emitter` · `@TransactionalEventListener` · `Micrometer`

---

## Quality & delivery

- **Integration tests against real infrastructure.** Tests boot the full Spring context against a
  **PostGIS** database started by **Testcontainers**. The MQTT gateway is tested against a real
  **Emitter broker container**, including a test that the API still starts when the broker is
  unreachable.
- **Versioned schema.** Every database change is a Flyway migration, applied on startup.
- **Configuration through the environment.** Database, JWT secret, FF3 key, CORS origins and
  broker settings are all injected as environment variables. No secret lives in the repository.
- **Docker.** A multi-stage build compiles the boot JAR with Gradle and ships it on a slim
  JRE 21 Alpine image. The API and the broker run on Railway.

---

## License

See [LICENSE.md](LICENSE.md).
