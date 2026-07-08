# Задание 2: Проектирование API
 
## 1. Пример REST API запроса
 
При открытии экрана «Выберите магазин» мобильное приложение выполняет следующий запрос:
 
```http
GET /api/v1/partners/stores HTTP/1.1
Host: api.petrushka-zelenaya.ru
Accept: application/json
Authorization: Bearer <access_token>
User-Agent: PetrushkaMobile/1.2.3 (iOS 18.0)
```
 
## 2. Пример ответа REST API
 
```json
{
  "success": true,
  "data": {
    "stores": [
      {
        "id": "001",
        "name": "METRO",
        "delivery_info": "Ближайшая доставка сегодня 21:00-23:00",
        "logo_url": "https://cdn.petrushka-zelenaya.ru/logos/metro.png",
        "external_url": "https://www.metro.ru/"
      },
      {
        "id": "002",
        "name": "Ашан",
        "delivery_info": "Ближайшая доставка сегодня 18:00-20:00",
        "logo_url": "https://cdn.petrushka-zelenaya.ru/logos/auchan.png",
        "external_url": "https://www.auchan.ru/"
      },
      {
        "id": "003",
        "name": "ВкусВилл",
        "delivery_info": "Быстрая доставка от 20 до 60 минут",
        "logo_url": "https://cdn.petrushka-zelenaya.ru/logos/vkusvill.png",
        "external_url": "https://vkusvill.ru/"
      },
      {
        "id": "004",
        "name": "ВИКТОРИЯ",
        "delivery_info": "Ближайшая доставка сегодня 17:00-19:00",
        "logo_url": "https://cdn.petrushka-zelenaya.ru/logos/victoria.png",
        "external_url": "https://www.victoria.ru/"
      }
    ]
  },
  "meta": {
    "total": 4,
    "timestamp": "2026-07-08T17:43:00Z"
  }
}
```
