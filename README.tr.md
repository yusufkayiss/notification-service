# Bildirim Mikroservisi (`notification-service`)

**Dil:** [English](README.md) | Türkçe

[![Enterprise CI Pipeline](https://github.com/yusufkayiss/notification-service/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/yusufkayiss/notification-service/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-brightgreen?logo=springboot)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Spring%20AMQP-FF6600?logo=rabbitmq)
![Tracing](https://img.shields.io/badge/Tracing-128--bit%20Brave%20%26%20Zipkin-blueviolet)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)

**E-Ticaret Mikroservis Platformu** kapsamında, **RabbitMQ** üzerinden sipariş olaylarını tüketen; **128-bit Brave / W3C Trace Context** izleme ve **Prometheus** metrik desteğine sahip asenkron bildirim mikroservisi.

## Genel Bakış

`notification-service`, **Java 21** ve **Spring Boot 4.1** (Spring AMQP) ile geliştirilmiş olay güdümlü (event-driven) bildirim mikroservisidir. `ecommerce-core-api` tarafından **RabbitMQ** üzerine yayınlanan `OrderCreatedEvent` mesajlarını tüketerek sipariş onay loglarını ve e-posta bildirim simülasyonunu ana sipariş akışını bloklamadan asenkron yürütür.

## Mikroservis Ekosistemi

| Servis | GitHub Deposu | Port | Teknoloji Yığını & Sorumluluk |
| :--- | :--- | :---: | :--- |
| **API Gateway** | [`api-gateway`](https://github.com/yusufkayiss/api-gateway) | `8080` | `Java 21`, `Spring Cloud Gateway`, `Redis`, `Resilience4j`<br>Giriş noktası, JWT doğrulama, `X-User-Id` enjeksiyonu, Rate Limiting ve Circuit Breaker. |
| **Core Domain API** | [`ecommerce-core-api`](https://github.com/yusufkayiss/ecommerce-core-api) | `8081` | `Java 17`, `Spring Boot 3.2`, `PostgreSQL`, `Redis`, `Elasticsearch`, `RabbitMQ`<br>Auth/RBAC, Katalog, Arama, Sepet, Transactional Outbox ve Saga Stok Orkestratörü. |
| **Notification Service** | [`notification-service`](https://github.com/yusufkayiss/notification-service) | `8082` | `Java 21`, `Spring Boot 4.1`, `RabbitMQ`, `Brave/Zipkin`<br>Sipariş olaylarını dinleyip bildirim loglama ve simüle e-posta akışı. |
| **Payment Service** | [`payment-service`](https://github.com/yusufkayiss/payment-service) | `8083` | `Java 21`, `Spring Boot 3.2`, `PostgreSQL`, `Flyway`, `RabbitMQ`<br>Idempotent ödeme işleme, Transactional Outbox ve Saga telafi (compensation) olayları. |

## Mimari & Olay Akışı

```mermaid
graph TD
    Gateway["API Gateway :8080"] -->|"POST /api/v1/orders"| CoreAPI["ecommerce-core-api :8081"]
    CoreAPI -->|"OrderCreatedEvent + W3C Traceparent"| Exchange["RabbitMQ Exchange"]
    Exchange -->|"Mesajı Yönlendir"| Queue["order.created.queue"]
    Queue -->|"AMQP Tüketimi"| Consumer["OrderConsumer<br/>(notification-service :8082)"]
    Consumer -->|"İşle & Logla"| Email["Simüle E-posta Bildirimi"]
    Consumer -.->|"128-bit Span Aktarımı"| Zipkin["Zipkin Dağıtık İzleme"]

    style Consumer fill:#143322,stroke:#22c55e,color:#fff
    style Zipkin fill:#1e1b4b,stroke:#8b5cf6,color:#fff
    style Email fill:#161b22,stroke:#30363d,color:#e6edf3
```

## Öne Çıkan Özellikler

- **Asenkron Olay Tüketimi (`OrderConsumer`):** `order.created.queue` kuyruğunu dinleyen Spring AMQP yapısı ile bildirim loglama ve simüle e-posta akışını senkron sipariş onayından ayırır.
- **Dağıtık İzleme (Distributed Tracing):** RabbitMQ mesaj başlıkları üzerinden **128-bit Brave** ve **W3C `traceparent`** bağlam yayılımı sağlayarak asenkron işlemleri **Zipkin** üzerinde üst servis izleriyle birleştirir.
- **Gözlemlenebilirlik ve Profiller:** Prometheus uyumlu `/actuator/prometheus`, `/actuator/health` ve `/actuator/info` uç noktaları ile `prod` ve `test` Spring profillerini destekler.
- **Konteyner Paketleme ve CI:** Çok aşamalı `Dockerfile` ve `./mvnw verify -B` ile Docker build doğrulaması çalıştıran **GitHub Actions** hattı (`ci.yml`).

## Kurulum ve Çalıştırma

### Yol 1: Docker Compose ile Çalıştırma
`ecommerce-core-api/compose.yaml` içinde şu an tanımlı üç mikroservis deposu (`api-gateway`, `ecommerce-core-api`, `notification-service`) aynı ana klasörde klonlanmış olmalıdır. (`payment-service` henüz `compose.yaml` dosyasına dahil değildir.) `ecommerce-core-api` dizininden:

```bash
docker compose up --build -d
```

Bildirim servisi loglarını izlemek için:
```bash
docker compose logs -f notification-service
```

### Yol 2: Tek Başına Docker ile Çalıştırma
```bash
docker build -t notification-service .
docker run -p 8082:8081 \
  -e SPRING_PROFILES_ACTIVE=prod \
  --name notification-service notification-service
```

### Yol 3: Maven ile Lokal Çalıştırma
RabbitMQ'nun `5672` portunda çalıştığından emin olduktan sonra:
```bash
git clone [https://github.com/yusufkayiss/notification-service.git](https://github.com/yusufkayiss/notification-service.git)
cd notification-service
./mvnw spring-boot:run
```
