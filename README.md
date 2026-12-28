# Fun Student

Учебный проект на Java 21 и Spring Boot. Веб-кабинет поддерживает просмотр студентов, управление карточками и управление учётными записями в зависимости от роли пользователя.

## Запуск в Docker

Запустите Docker Desktop и из корня проекта выполните `cp .env.example .env`. В Windows PowerShell используйте `Copy-Item .env.example .env`. Заполните файл один раз перед первым запуском:

- `DB_PASSWORD` — пароль для новой базы PostgreSQL.
- `JWT_SECRET` — ключ в Base64. Сгенерируйте командой `openssl rand -base64 32`.
- `ADMIN_PASSWORD` — пароль для входа под `admin@example.com`.
- `TEACHER_PASSWORD` и `SUPER_ADMIN_PASSWORD` — необязательные пароли для двух других ролей.

Если порт 8080 занят, измените `APP_PORT` и используйте выбранный порт в адресах ниже.

```sh
docker compose up -d --build
docker compose ps
docker compose logs -f app
```

Контейнер `db` запускает PostgreSQL 17. После успешной проверки готовности базы контейнер `app` запускает Spring Boot на Java 21. Flyway создаёт структуру в схеме `students_schema`. Дождитесь сообщения `Started StudentApplication` и откройте [кабинет](http://localhost:8080). Ctrl+C завершает просмотр журнала. Команда `docker compose down` останавливает проект, данные остаются в томе `postgres_data`. Пароли существующих аккаунтов при перезапуске не меняются.

## Swagger UI и журнал запросов

1. Откройте [Swagger UI](http://localhost:8080/swagger-ui/index.html). Спецификация OpenAPI доступна по адресу [/v3/api-docs](http://localhost:8080/v3/api-docs).
2. В разделе «Вход» выберите `POST /api/v1/auth/login`, нажмите **Try it out**, укажите email `admin@example.com` и пароль администратора в полях JSON. Нажмите **Execute**.
3. Скопируйте значение `token` без кавычек, нажмите **Authorize**, вставьте токен без префикса Bearer и подтвердите вход.
4. Выполните `GET /api/v1/student`. Для проверки разграничения прав выполните `GET /api/v1/users` с тем же токеном. Список студентов доступен администратору, а список аккаунтов требует роли SUPER_ADMIN.
5. Откройте журнал командой `docker compose logs --tail=30 app`. Фильтр запросов записывает HTTP-метод, путь, статус и время в миллисекундах. Для успешного ответа используется INFO, для 4xx — WARN, для 5xx — ERROR. Тела запросов и заголовки авторизации в эти записи не входят.

Для просмотра истории миграций в Docker выполните:

```sh
docker compose exec db psql -U student -d students_db -c "SELECT version, description, success FROM students_schema.flyway_schema_history ORDER BY installed_rank;"
```

## Локальный запуск

1. Запустите PostgreSQL на порту 5432 и создайте базу `students_db`. По умолчанию проект подключается с именем пользователя `postgres`.
2. Задайте `DB_PASSWORD` для подключения к базе и `JWT_SECRET` для подписи токенов. Ключ можно сгенерировать командой `openssl rand -base64 32`.
3. Чтобы при первом запуске создать нужные учётные записи, задайте индивидуальные пароли через переменные окружения.

   | Переменная | Email | Роль |
   | --- | --- | --- |
   | `SUPER_ADMIN_PASSWORD` | superadmin@example.com | Управление учётными записями |
   | `ADMIN_PASSWORD` | admin@example.com | Управление студентами |
   | `TEACHER_PASSWORD` | teacher@example.com | Просмотр студентов |

4. Запустите `sh mvnw spring-boot:run` и откройте [кабинет](http://localhost:8080).

Исходный проект — [dorzhogun/fun-student](https://github.com/dorzhogun/fun-student).

## Тесты и покрытие

Из корня проекта на JDK 21 выполните:

```sh
sh mvnw clean verify
```

JUnit запускает приложение с отдельной базой H2 в памяти. Для тестов не требуется запускать PostgreSQL, задавать пароли или занимать порт 8080.

JaCoCo сохраняет HTML-отчёт в `target/site/jacoco/index.html`. Maven проверяет, что тесты покрывают минимум 70% строк Java-кода. В отчёте также видны покрытие ветвей и непокрытые строки по каждому классу.

## Миграции базы данных

Flyway выполняет SQL-файлы из `src/main/resources/db/migration` перед запуском приложения. Миграция `V1__create_initial_tables.sql` создаёт таблицы студентов, пользователей, ролей и последовательность идентификаторов. Hibernate проверяет структуру через `ddl-auto: validate`.

Для новой базы достаточно обычного запуска. Выполненные версии записываются в `students_schema.flyway_schema_history`. Следующие изменения добавляются отдельными файлами, например `V2__add_birth_date.sql`. Применённые файлы менять нельзя.

Если база уже создана предыдущей версией приложения через Hibernate, сначала сохраните резервную копию и убедитесь, что в схеме `students_schema` есть таблицы `students`, `users`, `user_roles` и последовательность `students_seq`. Для первого запуска с такой базой выполните:

```sh
SPRING_FLYWAY_BASELINE_ON_MIGRATE=true SPRING_FLYWAY_BASELINE_VERSION=1 sh mvnw spring-boot:run
```

Эта команда отмечает существующую схему как версию 1. При следующих запусках используйте обычную команду. Для проверки установки с нуля используйте отдельную пустую базу.

Команда `sh mvnw clean verify` проверяет применение той же миграции в тестовой базе H2, повторный запуск Flyway и работу API.
