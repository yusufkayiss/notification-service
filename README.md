# Notification Microservice (`notification-service`)

**Language:** English | [Türkçe](README.tr.md)

[![Enterprise CI Pipeline](https://github.com/yusufkayiss/notification-service/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/yusufkayiss/notification-service/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-brightgreen?logo=springboot)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Spring%20AMQP-FF6600?logo=rabbitmq)
![Tracing](https://img.shields.io/badge/Tracing-128--bit%20Brave%20%26%20Zipkin-blueviolet)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)

Event-driven notification microservice consuming order events via **RabbitMQ** with **128-bit Brave / W3C Trace Context** propagation and **Prometheus** metrics as part of the **E-Commerce Microservices Platform**.

## Overview

`notification-service` is an asynchronous microservice built with **Java 21** and **Spring Boot 4.1** (Spring AMQP). It consumes `OrderCreatedEvent` messages published by `ecommerce-core-api` through **RabbitMQ** and runs customer notification workflows (order confirmation logging and simulated email dispatch) without blocking core checkout requests.

## Microservices Ecosystem

| Service | Repository | Port | Stack & Responsibility |
| :--- | :--- | :---: | :--- |
| **API Gateway** | [`api-gateway`](https://github.com/yusufkayiss/api-gateway) | `8080` | `Java 21`, `Spring Cloud Gateway`, `Redis`, `Resilience4j`<br>Entry point, JWT validation, `X-User-Id` propagation, Rate Limiting & Circuit Breaker. |
| **Core Domain API** | [`ecommerce-core-api`](https://github.com/yusufkayiss/ecommerce-core-api) | `8081` | `Java 17`, `Spring Boot 3.2`, `PostgreSQL`, `Redis`, `Elasticsearch`, `RabbitMQ`<br>Auth/RBAC, Catalog, Search, Cart, Transactional Outbox & Saga Inventory Orchestrator. |
| **Notification Service** | [`notification-service`](https://github.com/yusufkayiss/notification-service) | `8082` | `Java 21`, `Spring Boot 4.1`, `RabbitMQ`, `Brave/Zipkin`<br>Asynchronous consumer listening to order events for notification logging and simulated email dispatch. |
| **Payment Service** | [`payment-service`](https://github.com/yusufkayiss/payment-service) | `8083` | `Java 21`, `Spring Boot 3.2`, `PostgreSQL`, `Flyway`, `RabbitMQ`<br>Idempotent payment processing, Transactional Outbox & Saga compensation events. |

## Architecture & Event Flow

```mermaid
graph TD
    Gateway["API Gateway :8080"] -->|"POST /api/v1/orders"| CoreAPI["ecommerce-core-api :8081"]
    CoreAPI -->|"Publish OrderCreatedEvent + W3C Traceparent"| Exchange["RabbitMQ Exchange"]
    Exchange -->|"Route Message"| Queue["order.created.queue"]
    Queue -->|"AMQP Consume"| Consumer["OrderConsumer<br/>(notification-service :8082)"]
    Consumer -->|"Process & Log"| Email["Simulated Email Notification"]
    Consumer -.->|"128-bit Span Export"| Zipkin["Zipkin Distributed Tracing"]

    style Consumer fill:#143322,stroke:#22c55e,color:#fff
    style Zipkin fill:#1e1b4b,stroke:#8b5cf6,color:#fff
    style Email fill:#161b22,stroke:#30363d,color:#e6edf3
```

## Key Engineering Highlights

- **Asynchronous Event Consumption (`OrderConsumer`):** Decouples notification logging and simulated email dispatch from synchronous order creation using Spring AMQP listeners bound to `order.created.queue`.
- **Distributed Tracing:** Configured with **128-bit Brave** tracing and **W3C `traceparent`** context propagation over AMQP headers so asynchronous spans link back to upstream API Gateway and Core API traces in **Zipkin**.
- **Observability & Profiles:** Exposes `/actuator/health`, `/actuator/info`, and `/actuator/prometheus` metrics, alongside `prod` and `test` Spring profiles.
- **Container Packaging & CI:** Multi-stage `Dockerfile` and **GitHub Actions** Maven CI pipeline (`ci.yml`) running `./mvnw verify -B` and Docker build verification.

## Getting Started

### Option 1: Run Platform via Docker Compose
The three services currently defined in `ecommerce-core-api/compose.yaml` (`api-gateway`, `ecommerce-core-api`, and `notification-service`) should be cloned into the same parent folder. (`payment-service` is not yet included in `compose.yaml`.) From the `ecommerce-core-api` directory:

```bash
docker compose up --build -d
```

View notification logs:
```bash
docker compose logs -f notification-service
```

### Option 2: Run Standalone via Docker
```bash
docker build -t notification-service .
docker run -p 8082:8081 \
  -e SPRING_PROFILES_ACTIVE=prod \
  --name notification-service notification-service
```

### Option 3: Run Locally via Maven
Ensure RabbitMQ is running locally on port `5672`:
```bash
git clone [https://github.com/yusufkayiss/notification-service.git](https://github.com/yusufkayiss/notification-service.git)
cd notification-service
./mvnw spring-boot:run
```
