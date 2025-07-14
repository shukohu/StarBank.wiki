# REST API (OpenAPI)

## 📌 Рекомендации

GET/recommendation/{userId}

Ответ: список рекомендаций

---

## 📌 Правила

POST /rule

Добавить правило

GET /rule

Получить список всех правил

DELETE /rule/{productId}

Удалить правило

---

## 📌 Статистика

GET /rule/stats

Ответ:
```json
{
  "stats": [
    { "rule_id": "xxx", "count": 3 },
    { "rule_id": "yyy", "count": 0 }
  ]
}

📌 Кеш и Инфо
POST /management/clear-caches
GET  /management/info
