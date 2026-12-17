# Практический кейс: разбор ошибки API `502 Bad Gateway` и сетевых логов при оформлении заказа

🌐 [Read in English](README.md)

Разбор инцидента при оформлении заказа на стороне API и сетевого уровня: анализ HTTP-статуса `502 Bad Gateway`, заголовков (`X-Request-Id`, `Content-Type`), тела ответа, консольных ошибок клиента и воспроизведение через `cURL` / `DevTools` с оформленным баг-репортом (`BUG-102`).
## Контекст инцидента

При нажатии кнопки **«Оформить заказ»** в корзине интернет-магазина клиент отображает сообщение *«Не удалось завершить оформление заказа. Попробуйте позже»*, а заказ в системе не создается.
## Что проверено по сетевым и клиентским логам

1. **DevTools → Network (`Fetch/XHR`):**
   - Запрос: `POST /api/v1/checkout/orders`
   - Request Headers:
     - `Content-Type: application/json`
     - `Authorization: Bearer <REDACTED_TOKEN>`
     - `Idempotency-Key: 9f4c2b1e-7a0d-4c8b-9e12-34567890abcd`
   - Response Status: `502 Bad Gateway` (время ожидания ответа - `10.4 с`)
   - Response Headers:
     - `Content-Type: application/json`
     - `X-Request-Id: req-884210-checkout`
   - Response Body:
```json
     {
       "error": "UPSTREAM_TIMEOUT",
       "message": "Payment/pricing upstream did not respond in time",
       "requestId": "req-884210-checkout"
     }
```
2. **DevTools → Console:**
   - Нет необработанных исключений JavaScript (`Uncaught`), клиент корректно перехватил `502` и показал баннер ошибки, но **не заблокировал повторную отправку** при быстром повторном клике по кнопке.
3. **Проверка через `cURL` (изоляция от UI):**
```bash
	curl -i -X POST "[https://example-shop.test/api/v1/checkout/orders
	(https://example-shop.test/api/v1/checkout/orders)" \
	-H "Content-Type: application/json" \
	-H "Authorization: Bearer <REDACTED_TOKEN>" \
	-H "Idempotency-Key: 9f4c2b1e-7a0d-4c8b-9e12-34567890abcd" \
	-d '{"cartId":"cart-551","deliveryMethod":"courier"}'
```
## Выводы QA по логам и поведению системы

- **Причина ошибки на стороне сервера / интеграции:** апстрим-сервис расчета цены/резерва отвечает с таймаутом, из-за чего шлюз возвращает `502 Bad Gateway` с `X-Request-Id: req-884210-checkout` для быстрого поиска в логах бэкенда.
- **Сопутствующий дефект на клиенте:** при медленном/ошибочном ответе кнопка оформления заказа остается активной и позволяет отправить повторный `POST` с тем же `Idempotency-Key` до получения ответа, что усложняет диагностику состояния корзины.

## Баг-репорт: `BUG-102`

| **Поле**             | **Значение**                                      |
| -------------------- | ------------------------------------------------- |
| **Идентификатор**    | `BUG-102`                                         |
| **Проект**           | Online Store Web                                  |
| **Модуль / Раздел**  | Корзина и оформление заказа (`Checkout`)          |
| **Окружение**        | Chrome 131 / Windows 11, Staging / Production API |
| **Автор**            | TanyaBader                                        |
| **Дата обнаружения** | `16.12.2026`                                      |
| **Статус**           | Open                                              |

- **Заголовок:** `POST /api/v1/checkout/orders` возвращает `502 Bad Gateway` (`UPSTREAM_TIMEOUT`) при оформлении заказа.
- **Серьезность (Severity):** Critical (Критическая)
- **Приоритет (Priority):** High (Высокий)
- **Предусловия:**
    - Пользователь авторизован в магазине;    
    - В корзине есть минимум один доступный товар.    
- **Шаги воспроизведения:**
    1. Открыть корзину с добавленным товаром.    
    2. Нажать кнопку **«Оформить заказ»**.    
    3. Зафиксировать ответ сервера в **DevTools → Network** и поведение интерфейса.    
- **Ожидаемый результат:** Запрос `POST /api/v1/checkout/orders` завершается со статусом `200`/`201`, создается заказ, пользователь переходит на экран подтверждения заказа.
- **Фактический результат:** Запрос `POST /api/v1/checkout/orders` спустя ~10 секунд возвращает `502 Bad Gateway` (`UPSTREAM_TIMEOUT`, `X-Request-Id: req-884210-checkout`), заказ не создается.
- **Частота воспроизведения:** Периодически при повышенной нагрузке на апстрим (воспроизводится через `cURL` и в UI).

### Вложения и сетевые артефакты

- **Request / Response:** `POST /api/v1/checkout/orders` → `502 Bad Gateway`, `requestId: req-884210-checkout`.
- **Команда воспроизведения:** приведенный выше запрос через `cURL` с замаскированным токеном `<REDACTED_TOKEN>`.
