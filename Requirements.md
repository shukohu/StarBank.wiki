# 📦 Инструкция по развертыванию StarBank

## 🔧 Требуемые сервисы

Для корректной работы приложения необходимы:

- ✅ Java 17 или выше  
- ✅ Maven 3.6+  
- ✅ PostgreSQL — база данных транзакций  
- ✅ H2 Database — база данных правил  
- ✅ Telegram Bot (бот зарегистрирован в @BotFather)  
- ✅ Доступ в интернет (для Telegram Bot API)

---

## ⚙️ Сборка JAR-архива

Выполните следующую команду в корне проекта:

```bash
./mvnw clean package             


java -jar target/star-bank-0.0.1-SNAPSHOT.jar


SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/starbank
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=your_password
TELEGRAM_BOT_TOKEN=your_bot_token          