# Задание https://github.com/netology-code/micros-homeworks/blob/main/11-microservices-02-principles.md

Вы работаете в крупной компании, которая строит систему на основе микросервисной архитектуры. Вам как DevOps-специалисту необходимо выдвинуть предложение по организации инфраструктуры для разработки и эксплуатации.

# Задача 1: API Gateway
Предложите решение для обеспечения реализации API Gateway. Составьте сравнительную таблицу возможностей различных программных решений. На основе таблицы сделайте выбор решения.

Решение должно соответствовать следующим требованиям:

маршрутизация запросов к нужному сервису на основе конфигурации,
возможность проверки аутентификационной информации в запросах,
обеспечение терминации HTTPS.
Обоснуйте свой выбор.

## API Gateway
Рассмотрим популярные решения:

- NGINX
- Kong
- Traefik
- HAProxy
- Envoy


## Сравнительная таблица возможностей

| Возможность | NGINX | Kong | Traefik | HAProxy | Envoy |
|-------------|-------|------|---------|---------|-------|
| **Маршрутизация** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **HTTPS termination** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Аутентификация (JWT, OAuth)** | ⚠️ (через модули) | ✅ | ⚠️ | ⚠️ | ✅ |
| **Rate limiting** | ⚠️ | ✅ | ⚠️ | ⚠️ | ✅ |
| **Service discovery** | ❌ | ⚠️ | ✅ | ❌ | ✅ |
| **Простота настройки** | ✅ | ⚠️ | ✅ | ⚠️ | ❌ |
| **Производительность** | 🔥 высокая | высокая | средняя | 🔥 очень высокая | высокая |

### Легенда
- ✅ — полная поддержка
- ⚠️ — частичная поддержка / требуется дополнительная настройка
- ❌ — отсутствует
- 🔥 — выдающаяся характеристика



### 👉 Рекомендация: Kong

Почему:
из коробки:

- JWT / OAuth2
- rate limiting
- ACL
- удобная модель plugins
- хорошо масштабируется
- есть declarative config (DB-less режим)
### Когда НЕ брать Kong:
- если нужен максимально простой gateway → взять NGINX
- если Kubernetes-first → Traefik или Envoy



# Задача 2: Брокер сообщений
Составьте таблицу возможностей различных брокеров сообщений. На основе таблицы сделайте обоснованный выбор решения.

Решение должно соответствовать следующим требованиям:

поддержка кластеризации для обеспечения надёжности,
хранение сообщений на диске в процессе доставки,
высокая скорость работы,
поддержка различных форматов сообщений,
разделение прав доступа к различным потокам сообщений,
простота эксплуатации.
Обоснуйте свой выбор.


# ✅ Задача 2: Брокер сообщений
🔹 Кандидаты
 - Apache Kafka
 - RabbitMQ
 - NATS
 - Apache Pulsar
 
## Сравнительная таблица возможностей

| Возможность | Apache Kafka | RabbitMQ | NATS | Apache Pulsar |
|-------------|--------------|----------|------|---------------|
| **Кластеризация** | ✅ | ✅ | ✅ | ✅ |
| **Хранение сообщений** | ✅ | ✅ | ✅ | ✅ |
| **Скорость работы** | 🔥 высокая | 🔥 высокая | 

Выбор

## Рекомендация: Apache Kafka

### Почему:
- гарантированное хранение сообщений на диске
- высокая throughput (миллионы сообщений/сек)
- удобная работа с потоками (topics, partitions)
- отлично подходит для микросервисов и event-driven архитектуры
#### Альтернатива:
- RabbitMQ → проще, если нагрузки меньше
- NATS → если ultra-low latency важнее durability


# Задача 3: API Gateway


Есть три сервиса:
minio

хранит загруженные файлы в бакете images,
S3 протокол,
uploader

принимает файл, если картинка сжимает и загружает его в minio,
POST /v1/upload,
security

регистрация пользователя POST /v1/user,
получение информации о пользователе GET /v1/user,
логин пользователя POST /v1/token,
проверка токена GET /v1/token/validation.
Необходимо воспользоваться любым балансировщиком и сделать API Gateway:
POST /v1/register

Анонимный доступ.
Запрос направляется в сервис security POST /v1/user.
POST /v1/token

Анонимный доступ.
Запрос направляется в сервис security POST /v1/token.
GET /v1/user

Проверка токена. Токен ожидается в заголовке Authorization. Токен проверяется через вызов сервиса security GET /v1/token/validation/.
Запрос направляется в сервис security GET /v1/user.
POST /v1/upload

Проверка токена. Токен ожидается в заголовке Authorization. Токен проверяется через вызов сервиса security GET /v1/token/validation/.
Запрос направляется в сервис uploader POST /v1/upload.
GET /v1/user/{image}

Проверка токена. Токен ожидается в заголовке Authorization. Токен проверяется через вызов сервиса security GET /v1/token/validation/.
Запрос направляется в сервис minio GET /images/{image}.
Ожидаемый результат
Результатом выполнения задачи должен быть docker compose файл, запустив который можно локально выполнить следующие команды с успешным результатом. Предполагается, что для реализации API Gateway будет написан конфиг для NGinx или другого балансировщика нагрузки, который будет запущен как сервис через docker-compose и будет обеспечивать балансировку и проверку аутентификации входящих запросов. Авторизация curl -X POST -H 'Content-Type: application/json' -d '{"login":"bob", "password":"qwe123"}' http://localhost/token

Загрузка файла

curl -X POST -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJib2IifQ.hiMVLmssoTsy1MqbmIoviDeFPvo-nCd92d4UFiN2O2I' -H 'Content-Type: octet/stream' --data-binary @yourfilename.jpg http://localhost/upload

Получение файла curl -X GET http://localhost/images/4e6df220-295e-4231-82bc-45e4b1484430.jpg


https://github.com/netology-code/devkub-homeworks/tree/main/11-microservices-02-principles


# Поднимаем 



# логин
curl -X POST http://localhost/v1/token

# upload
curl -X POST -H "Authorization: Bearer TOKEN" \
  --data-binary @file.jpg http://localhost/v1/upload

# download
curl http://localhost/v1/user/image.jpg





![alt text](image.png)
## Тест 
```
curl -X POST http://localhost/auth/token \
  -H "Content-Type: application/json" \
  -d '{"login":"bob","password":"qwe123"}'
```
![alt text](image-1.png)

Создадим писель
```
echo -n "/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCAABAAEDASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtREAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwD3+iiigD//2Q==" | base64 -d > test.jpg
```

```
 curl -X POST http://localhost/upload/ -H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJib2IifQ.hiMVLmssoTsy1MqbmIoviDeFPvo-nCd92d4UFiN2O2I" -H "Content-Type: application/octet-stream" --data-binary @test.jpg

```
![alt text](image-2.png)
```
curl http://localhost/storage/data/0b7631ab-e771-4d9c-b685-f464fb74e21b.jpg -o test2.jpg
```
```
file test2.jpg
```
![alt text](image-3.png)