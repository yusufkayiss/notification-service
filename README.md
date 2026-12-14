# Notification Microservice (`notification-service`)

[![Java CI with Maven](https://github.com/yusufkayiss/notification-service/actions/workflows/maven.yml/badge.svg?branch=main)](https://github.com/yusufkayiss/notification-service/actions/workflows/maven.yml)
![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.x-brightgreen?logo=springboot)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Spring%20AMQP-FF6600?logo=rabbitmq)
![Tracing](https://img.shields.io/badge/Tracing-128--bit%20Brave%20%26%20Zipkin-blueviolet)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)

Decoupled, event-driven notification microservice consuming real-time order events via **RabbitMQ** with **128-bit Brave / W3C Trace Context** propagation and **Prometheus** observability as part of the **E-Commerce Microservices Platform**.

---

## English

### Overview

`notification-service` is an asynchronous, lightweight microservice built with **Java 21** and **Spring Boot 4.x** (Spring AMQP). It consumes `OrderCreatedEvent` messages published by `ecommerce-core-api` through **RabbitMQ** and executes customer notification workflows (order confirmation logging and simulated email dispatch) without blocking core checkout latency.

### Microservices Ecosystem

| Service | Repository | Port | Stack & Responsibility |
| :--- | :--- | :---: | :--- |
| **API Gateway** | [`api-gateway`](https://github.com/yusufkayiss/api-gateway) | `8080` | `Java 21`, `Spring Cloud Gateway`, `Redis`, `Resilience4j`<br>Central entry point, JWT validation, `X-User-Id` propagation, Rate Limiting & Circuit Breaker. |
| **Core Domain API** | [`ecommerce-core-api`](https://github.com/yusufkayiss/ecommerce-core-api) | `8081` | `Java 17`, `Spring Boot 3.2`, `PostgreSQL`, `Redis`, `Elasticsearch`, `RabbitMQ`<br>Auth/RBAC, Catalog, Search, Cart, Transactional Outbox & Saga Inventory Orchestrator. |
| **Notification Service** | [`notification-service`](https://github.com/yusufkayiss/notification-service) | `8082` | `Java 21`, `Spring Boot 4.x`, `RabbitMQ`, `Brave/Zipkin`<br>Asynchronous consumer listening to order/payment events for customer notifications. |
| **Payment Service** | [`payment-service`](https://github.com/yusufkayiss/payment-service) | `8083` | `Java 21`, `Spring Boot 3.2`, `PostgreSQL`, `Flyway`, `RabbitMQ`, `Redis`<br>Idempotent payment processing, Transactional Outbox & Saga compensation events. |

### Architecture & Event Flow

```mermaid
graph TD
    Gateway["API Gateway :8080"] -->|"POST /api/v1/orders"| CoreAPI["ecommerce-core-api :8081"]
    CoreAPI -->|"Publish OrderCreatedEvent + W3C Traceparent"| Exchange["RabbitMQ Exchange"]
    Exchange -->|"Route Message"| Queue["order.created.queue"]
    Queue -->|"AMQP Consume"| Consumer["OrderConsumer<br/>(notification-service :8082)"]
    Consumer -->|"Process & Log"| Email["Email Notification Output"]
    Consumer -.->|"128-bit Span Export"| Zipkin["Zipkin Distributed Tracing"]

    style Consumer fill:#143322,stroke:#22c55e,color:#fff
    style Zipkin fill:#1e1b4b,stroke:#8b5cf6,color:#fff
    style Email fill:#161b22,stroke:#30363d,color:#e6edf3
```

### Key Engineering Highlights

- **Asynchronous Event Consumption (`OrderConsumer`):** Decouples customer notification delivery from synchronous order creation using Spring AMQP listeners bound to `order.created.queue`.
- **End-to-End Distributed Tracing:** Configured with **128-bit Brave** tracing and **W3C `traceparent`** context propagation over AMQP headers so asynchronous spans seamlessly link back to upstream API Gateway and Core API traces in **Zipkin**.
- **Production Observability & Profiles:** Exposes `/actuator/health`, `/actuator/info`, and `/actuator/prometheus` metrics for monitoring, alongside dedicated `prod` and `test` Spring profiles.
- **Container-Ready Packaging:** Multi-stage `Dockerfile` and automated **GitHub Actions** Maven CI pipeline (`maven.yml`).

### Getting Started

#### Option 1: Run Full Platform via Docker Compose (Recommended)
All four microservice repositories should be cloned into the same parent folder. From the `ecommerce-core-api` directory:

```bash
docker compose up --build -d
```

View real-time notification logs:
```bash
docker compose logs -f notification-service
```

#### Option 2: Run Standalone via Docker
```bash
docker build -t notification-service .
docker run -p 8082:8081 \
  -e SPRING_PROFILES_ACTIVE=prod \
  --name notification-service notification-service
```

#### Option 3: Run Locally via Maven
Ensure RabbitMQ is running locally on port `5672`:
```bash
git clone https://github.com/yusufkayiss/notification-service.git
cd notification-service
./mvnw spring-boot:run
```

---

## Türkçe

### Genel Bakış

`notification-service`, **Java 21** ve **Spring Boot 4.x** (Spring AMQP) altyapısıyla geliştirilmiş, olay güdümlü (event-driven) bildirim mikroservisidir. `ecommerce-core-api` tarafından **RabbitMQ** üzerine yayınlanan `OrderCreatedEvent` mesajlarını tüketerek sipariş onay loglarını ve e-posta bildirim simülasyonunu ana sipariş akışını yavaşlatmadan asenkron olarak yürütür.

### Mikroservis Ekosistemi

| Servis | GitHub Deposu | Port | Teknoloji Yığını & Sorumluluk |
| :--- | :--- | :---: | :--- |
| **API Gateway** | [`api-gateway`](https://github.com/yusufkayiss/api-gateway) | `8080` | `Java 21`, `Spring Cloud Gateway`, `Redis`, `Resilience4j`<br>Tek giriş noktası, JWT doğrulama, `X-User-Id` enjeksiyonu, Rate Limiting ve Circuit Breaker. |
| **Core Domain API** | [`ecommerce-core-api`](https://github.com/yusufkayiss/ecommerce-core-api) | `8081` | `Java 17`, `Spring Boot 3.2`, `PostgreSQL`, `Redis`, `Elasticsearch`, `RabbitMQ`<br>Auth/RBAC, Katalog, Arama, Sepet, Transactional Outbox ve Saga Stok Orkestratörü. |
| **Notification Service** | [`notification-service`](https://github.com/yusufkayiss/notification-service) | `8082` | `Java 21`, `Spring Boot 4.x`, `RabbitMQ`, `Brave/Zipkin`<br>RabbitMQ üzerinden sipariş/ödeme olaylarını dinleyip asenkron bildirim işleme. |
| **Payment Service** | [`payment-service`](https://github.com/yusufkayiss/payment-service) | `8083` | `Java 21`, `Spring Boot 3.2`, `PostgreSQL`, `Flyway`, `RabbitMQ`, `Redis`<br>Idempotent ödeme işleme, Transactional Outbox ve Saga telafi (compensation) olayları. |

### Mimari & Olay Akışı

```mermaid
graph TD
    Gateway["API Gateway :8080"] -->|"POST /api/v1/orders"| CoreAPI["ecommerce-core-api :8081"]
    CoreAPI -->|"OrderCreatedEvent + W3C Traceparent"| Exchange["RabbitMQ Exchange"]
    Exchange -->|"Mesajı Yönlendir"| Queue["order.created.queue"]
    Queue -->|"AMQP Tüketimi"| Consumer["OrderConsumer<br/>(notification-service :8082)"]
    Consumer -->|"İşle & Logla"| Email["E-posta Bildirim Çıktısı"]
    Consumer -.->|"128-bit Span Aktarımı"| Zipkin["Zipkin Dağıtık İzleme"]

    style Consumer fill:#143322,stroke:#22c55e,color:#fff
    style Zipkin fill:#1e1b4b,stroke:#8b5cf6,color:#fff
    style Email fill:#161b22,stroke:#30363d,color:#e6edf3
```

### Öne Çıkan Mimari Özellikler

- **Asenkron Olay Tüketimi (`OrderConsumer`):** `order.created.queue` kuyruğunu dinleyen Spring AMQP yapısı ile bildirim süreçlerini senkron sipariş onay akışından tamamen ayırır.
- **Uçtan Uca Dağıtık İzleme (Distributed Tracing):** RabbitMQ mesaj başlıkları üzerinden **128-bit Brave** ve **W3C `traceparent`** bağlam yayılımı (propagation) sağlayarak asenkron işlemleri **Zipkin** üzerinde tek bir iz (trace) altında birleştirir.
- **Üretim Gözlemlenebilirliği ve Profiller:** Prometheus uyumlu `/actuator/prometheus` metrikleri, `/actuator/health` kontrolleri ile `prod` ve `test` Spring profillerini destekler.
- **Konteyner ve CI Otomasyonu:** `Dockerfile` paketlemesi ve otomatik **GitHub Actions** Maven CI hattı (`maven.yml`) ile doğrulanır.

### Kurulum ve Çalıştırma

#### Yol 1: Docker Compose ile Tüm Platformu Çalıştırma (Önerilen)
Dört mikroservis deposu aynı ana klasör altında klonlanmış olmalıdır. `ecommerce-core-api` dizininden:

```bash
docker compose up --build -d
```

Bildirim servisi loglarını canlı izlemek için:
```bash
docker compose logs -f notification-service
```

#### Yol 2: Tek Başına Docker ile Çalıştırma
```bash
docker build -t notification-service .
docker run -p 8082:8081 \
  -e SPRING_PROFILES_ACTIVE=prod \
  --name notification-service notification-service
```

#### Yol 3: Maven ile Lokal Çalıştırma
RabbitMQ'nun `5672` portunda çalıştığından emin olduktan sonra:
```bash
git clone https://github.com/yusufkayiss/notification-service.git
cd notification-service
./mvnw spring-boot:run
```
