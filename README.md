# marketplace-eureka

Сервер service discovery маркетплейса скинов CS на Netflix Eureka.

## Назначение

Все микросервисы (`marketplace-auth`, `marketplace-wallet`, `marketplace-catalog`, `marketplace-order`, `marketplace-gateway`) регистрируются здесь и находят друг друга по имени через `lb://<service-name>`.

## Стек

- Java 21, Spring Boot 4.1.1, Spring Cloud 2025.1.3
- `spring-cloud-starter-netflix-eureka-server`

## Конфигурация

| Параметр | Значение |
|---|---|
| `spring.application.name` | `eureka-server` |
| `server.port` | `8761` |
| `eureka.client.register-with-eureka` | `false` |
| `eureka.client.fetch-registry` | `false` |
| `eureka.server.enable-self-preservation` | `false` |

## Запуск

```bash
mvn spring-boot:run
```

В Docker (из `marketplace-infra`):

```bash
docker compose up --build eureka
```

Панель реестра: http://localhost:8761
