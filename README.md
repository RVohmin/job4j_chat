# job4j_chat

REST-приложение «Чат» без фронтенда на Spring Boot.

## Стек

- Java 14, Spring Boot 2.3.4
- Spring Security + JWT (регистрация и авторизация)
- Spring Data JPA, PostgreSQL
- Maven, Checkstyle

## Модели

- `Person` — пользователь (роли `USER`/`ADMIN`);
- `Room` — комната чата;
- `Message` — сообщение (привязано к комнате и автору).

## API

- `POST /persons/sign-up` — регистрация;
- `/persons`, `/rooms`, `/message` — CRUD-операции;
- JWT-токен передаётся в заголовке `Authorization`.

## Запуск

1. Создайте базу данных (по умолчанию `chat`) и настройте подключение в
   `src/main/resources/application.properties`.
2. `mvn spring-boot:run` — API будет доступен на
   [http://localhost:8080](http://localhost:8080).
