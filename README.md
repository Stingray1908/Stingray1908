## Привет! Я Александр 👋

### Java Backend Developer

Разрабатываю backend-сервисы на Java: проектирую REST API и реляционные модели данных, собираю микросервисные системы со событийной интеграцией через Kafka.

**Статус: открыт к предложениям (Open to opportunities)**

---

### Технологии и инструменты

- **Языки:** Java
- **Фреймворки:** Spring Boot, Spring Web, Spring Data JPA, Spring Cloud
- **Базы данных:** PostgreSQL, H2
- **Интеграции:** REST, gRPC, Apache Kafka
- **Тестирование:** JUnit, Mockito, MockMvc
- **Инфраструктура:** Docker, Docker Compose
- **Инструменты:** Git, GitHub, Maven, Postman, IntelliJ IDEA

---

## Проекты

### 🗺️ Explore With Me — дипломный проект
Сервис для поиска и публикации событий: пользователи создают события, находят
компанию по интересам, ставят оценки, подписываются друг на друга и получают
персональные рекомендации.

Архитектура — микросервисная, каждый сервис со своей БД:
- **core** — прикладные сервисы: события, комментарии, заявки, пользователи;
- **ewm-stats-service** — рекомендательный конвейер: collector → aggregator →
  analyzer (действия пользователей идут по gRPC, через Kafka в Avro,
  похожесть событий считается коллаборативной фильтрацией инкрементально);
- **infra** — api-gateway, config-server, discovery-server (Eureka).

**Стек:** Java 21, Spring Boot, Spring Cloud (Eureka, Config, Gateway, OpenFeign),
PostgreSQL, Apache Kafka, Avro, gRPC, Docker Compose, JUnit/Mockito.

→ Репозиторий: [explore-with-me-microservices](https://github.com/Stingray1908/explore-with-me-microservices)

### 🏠 Smart Home
Проект из двух независимых доменов на общей инфраструктуре (Eureka, Config Server,
Gateway) — учебный полигон по микросервисам и отказоустойчивости:
- **commerce** — магазин умной техники: заказы, склад, доставка, оплата.
  Классические микросервисы на REST + Feign, circuit breaker через Resilience4J,
  события (статусы заказов, возвраты) — асинхронно через Kafka.
- **telemetry** — обработка телеметрии умного дома: события датчиков идут по gRPC
  в Kafka (Avro), агрегатор формирует снапшоты состояния хабов, анализатор
  проверяет сценарии автоматизации и отправляет команды на устройства.

**Стек:** Java 21, Spring Boot, Spring Cloud, OpenFeign, Resilience4J,
Kafka, Avro, gRPC, PostgreSQL, Docker Compose.

→ Репозиторий: [plus-smart-home-tech](https://github.com/Stingray1908/plus-smart-home-tech)

### 📦 ShareIT — сервис аренды вещей
Peer-to-peer сервис аренды: пользователи публикуют вещи, бронируют чужие,
оставляют отзывы после аренды и создают запросы на недостающие вещи.

Архитектура — микросервисная: **gateway** (единая точка входа, валидация) и
**server** (бизнес-логика, PostgreSQL), обнаружение через Eureka, конфигурация
через Config Server. Отдельно отработаны бизнес-правила: пересечение интервалов
броней на уровне БД, проверка права на комментарий по истории аренд,
обогащение DTO без проблемы N+1 через `JOIN FETCH`.

**Стек:** Java 21, Spring Boot, Spring Cloud (Eureka, Config, Retry),
Spring Data JPA + Hibernate, PostgreSQL, Docker Compose, Maven.

→ Репозиторий: [java-shareit](https://github.com/Stingray1908/java-shareit) 

---

### Контакты

- Telegram: [@globeName](https://t.me/globeName)
- Email: job.track@mail.ru
- HH / LinkedIn: [link](https://hh.ru/resume/1a017cb8ff101569d20039ed1f4459587a7163)
