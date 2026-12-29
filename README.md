# Java и React · платежи, e-commerce, интеграции

Разрабатываю и поддерживаю интернет-магазин. Пишу сервисы на Java 21 и Spring Boot, работаю с PostgreSQL и Redis, делаю интерфейсы на React. Отдельный проект — мост между Telegram и MAX.

## Три задачи из моих проектов

### Что произойдёт, если запустить два возврата одновременно?

Для одного платежа второй запрос дожидается первого и заново проверяет остаток и незавершённые возвраты. Для разных платежей обращения к провайдеру могут идти параллельно. Оба сценария проверяю на PostgreSQL с имитацией платёжного API.

[Логика возврата](https://github.com/anarchistische-ecke/e-shop/blob/main/payment/src/main/java/com/example/payment/service/PaymentService.java#L462) · [Тест на конкурентные запросы](https://github.com/anarchistische-ecke/e-shop/blob/main/api/src/test/java/com/example/payment/service/PaymentServiceRefundConcurrencyPostgresTest.java#L92)

### Как вернуть покупателя из формы оплаты к его заказу?

В мобильной витрине заказ сохраняется до открытия платёжного виджета. В Playwright проверяю путь от заполнения формы до возврата на страницу того же заказа. В отдельном сценарии проверяю, что переход к оформлению не добавляет товар в корзину повторно.

[Компонент React](https://github.com/anarchistische-ecke/e-shop_frontend/blob/main/src/features/payment/EmbeddedPaymentPanel.js#L22) · [Встроенная оплата](https://github.com/anarchistische-ecke/e-shop_frontend/blob/main/e2e/embedded-payment.spec.js#L31) · [Мобильная корзина](https://github.com/anarchistische-ecke/e-shop_frontend/blob/main/e2e/mobile-cart-continuation.spec.js#L43)

### Как доставить сообщение, если один из двух каналов недоступен?

Мост сохраняет результат по каждому получателю. При повторной попытке пропускает подтверждённую доставку и сохраняет порядок сообщений в исходном чате. Другой чат в это время может продолжать отправку.

[Архитектура моста](https://github.com/anarchistische-ecke/telegram-max-bridge) · [Очередь доставки](https://github.com/anarchistische-ecke/telegram-max-bridge/blob/main/telegram-max-bridge/src/main/java/bridge/DeliveryQueue.java#L50) · [Тест на частичный сбой](https://github.com/anarchistische-ecke/telegram-max-bridge/blob/main/telegram-max-bridge/src/test/java/bridge/BridgeTest.java#L276)
