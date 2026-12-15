# marketplace-eureka

Сервер service discovery (реестр сервисов) для маркетплейса скинов CS. Построен на Netflix Eureka Server.

## Назначение

Все микросервисы (`marketplace-auth`, `marketplace-wallet`, `marketplace-catalog`, `marketplace-order`, `marketplace-gateway`) регистрируются здесь и находят друг друга по имени через `lb://<service-name>` (load-balanced) вместо прямых IP/портов.

## Стек

- Java 21, Spring Boot 4.1.1
- Spring Cloud 2025.1.3
- `spring-cloud-starter-netflix-eureka-server`

## Конфигурация (`application.yaml`)

| Параметр | Значение | Смысл |
|---|---|---|
| `spring.application.name` | `eureka-server` | имя приложения |
| `server.port` | `8761` | порт |
| `eureka.client.register-with-eureka` | `false` | сервер сам себя не регистрирует |
| `eureka.client.fetch-registry` | `false` | сервер не тянет реестр у других |
| `eureka.server.enable-self-preservation` | `false` | отключён режим самосохранения |

## Запуск

Локально:

```bash
mvn spring-boot:run
```

В Docker (из `marketplace-infra`):

```bash
docker compose up --build eureka
```

Контейнер: `marketplace-eureka`, порт `8761:8761`.

## Проверка

Панель реестра: http://localhost:8761

Все зарегистрированные сервисы видны на ней по имени.

## Взаимодействие с другими сервисами

Сервисы подключаются к Eureka через:

```yaml
eureka:
  client:
    service-url:
      defaultZone: http://${EUREKA_HOST:localhost}:${EUREKA_PORT:8761}/eureka/
```

Gateway маршрутизирует по имени (`lb://marketplace-auth` и т.д.) — именно Eureka предоставляет этот механизм.
