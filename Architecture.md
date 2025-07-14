# Архитектура приложения
## Диаграмма компонентов 
<img width="1325" height="277" alt="dia" src="https://github.com/user-attachments/assets/477e2f6c-0e78-42d4-a9d1-2a06fd00fca0" />

Описание:
- Контроллеры принимают запросы REST API
- Сервисы обрабатывают бизнес-логику
- Репозитории работают с БД PostgreSQL/H2
- Telegram-бот использует сервис рекомендаций
- Кеш используется через Caffeine
- Swagger сгенерирован через Springdoc

<img width="352" height="400" alt="activity" src="https://github.com/user-attachments/assets/abd895ed-d405-4d77-b9c3-f27c303c421b" />

Описывает:  
1. Получение запроса  
2. Проверка кеша  
3. Применение фиксированных и динамических правил  
4. Возврат рекомендаций