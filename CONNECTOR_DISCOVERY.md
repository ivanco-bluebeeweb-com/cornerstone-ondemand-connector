# Cornerstone OnDemand Connector — Discovery & Vendor API Specification

**Официальный сайт:** https://www.cornerstoneondemand.com  
**Базовый эндпоинт API:** `https://<tenant>.csod.com/services/api`  
**Схема авторизации:** OAuth 2.0 (Client Credentials Grant)

## Поддерживаемые сущности API
- пользователи learners (/users)
- курсы учебного каталога (/training)
- назначения курсов (/transcripts)
- сертификаты

## Архитектурные требования
- Использование безопасного клиента с контролем таймаутов, повторных попыток (backoff) и обработкой rate limit.
- Валидация входных данных через Pydantic-схемы без утечки чувствительных полей в логи.
- Тестовая точка проверки подключения: `GET /services/api/oauth2/token`.
