# Контрольная точка: API + PostgreSQL + Docker Compose

Проект представляет собой REST API на .NET 8 для управления задачами, работающий в связке с базой данных PostgreSQL. Вся система запускается через Docker Compose.

## Запуск проекта

1. Убедитесь, что у вас установлен и запущен Docker Desktop.
2. В корневой папке проекта выполните команду:
   ```bash
   docker compose up --build -d
   ## Скриншоты проверки работы

### 1. Статус контейнеров (docker compose ps)
![ps](screenshots/ps.png)

### 2. Создание товара (CRUD)
![create](screenshots/create.png)

### 3. Создание заказа (взаимодействие сервисов)
![order](screenshots/order.png)

### 4. Проверка сохранения данных после перезапуска (Volume)
![volume](screenshots/volume.png)