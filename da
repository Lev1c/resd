# VPN Main Backend

Основной backend для Telegram VPN-сервиса. Сервер хранит пользователей, тарифы, платежи, баланс, VPN-устройства и локации, а затем создает/обновляет клиентов на удаленных VPN-серверах через node-agent и 3x-ui.

## Стек

- Node.js + Express
- MongoDB + Mongoose
- Platega для платежей
- 3x-ui через отдельный node-agent на каждой VPN-локации
- VLESS Reality subscription links

## Быстрый Запуск

Основной backend:

```bash
npm install
cp .env.example .env
npm run seed
npm start
```

Документация по agent-server через Docker:

```text
infra/agent-server/README.md
```

Ручная настройка VPN-сервера, pm2, firewall и production-схема:

```text
docs/VPN_LOCATION_SETUP.md
```

## Переменные Окружения

Основные значения `.env`:

```env
PORT=3000
MONGO_URI=mongodb://127.0.0.1:27017/vpn_main
JWT_SECRET=change_me_super_secret

APP_BASE_URL=http://159.194.205.153:3000
EXTRA_DEVICE_PRICE_RUB=99

PLATEGA_BASE_URL=https://app.platega.io
PLATEGA_MERCHANT_ID=...
PLATEGA_SECRET=...
PLATEGA_PAYMENT_METHOD=2
PLATEGA_RETURN_URL=https://t.me/your_bot
PLATEGA_FAILED_URL=https://your_failed_url

PLATEGA_WEBHOOK_MERCHANT_ID=...
PLATEGA_WEBHOOK_SECRET=...
```

Не коммить реальные секреты из `.env`. Если реальные merchant/agent ключи попадали в репозиторий или чат, их нужно считать скомпрометированными и заменить.

## Архитектура

Поток пользователя:

```text
Telegram user
  -> main backend user upsert
  -> оплата тарифа или списание с баланса
  -> активация/продление подписки
  -> создание или получение VPN-устройства
  -> location agent /clients
  -> 3x-ui inbound client
  -> /sub/:subId HTML-страница или raw subscription payload
```

Важное правило: у каждого устройства пользователя отдельные `uuid`, `subId` и subscription URL. При продлении тарифа ссылка конкретного устройства остается стабильной, меняется только `expiryTime` в 3x-ui. Если ссылка утекла или была распространена, нужно ротировать именно это устройство: старый `uuid` удаляется из 3x-ui, старый `subId` перестает работать, пользователю выдается новая ссылка.

## Коллекции MongoDB

- `users`: пользователи Telegram.
- `plans`: тарифы. Поле `includedDevices` обычно равно `3`.
- `subscriptions`: состояние подписки пользователя.
- `payments`: платежи Platega/баланса. Важные поля: `amount`, `balanceAmount`, `providerAmount`, `appliedAt`.
- `userbalances`: текущий баланс пользователя.
- `balancetransactions`: история операций баланса.
- `subscriptionaddons`: дополнительные слоты устройств до конца текущей подписки.
- `userdevices`: реальные пользовательские устройства. У каждого устройства свой `uuid`, `subId`, `email`, статус и provisioning-статусы по локациям.
- `vpnaccounts`: legacy-аккаунты старой схемы. Используются только для мягкой миграции первого устройства.
- `locations`: VPN-локации, параметры agent и Reality.
- `internalservices`: HMAC-доступ для internal service auth.

## Начальные MongoDB Команды

Выполнить после деплоя или миграции:

```js
use vpn_main

db.plans.updateMany({}, { $set: { includedDevices: 3 } })

db.payments.updateMany(
  { kind: { $exists: false } },
  { $set: { kind: "plan", deviceSlots: 0 } }
)

db.payments.updateMany(
  { providerAmount: { $exists: false } },
  [{ $set: { providerAmount: "$amount", balanceAmount: 0 } }]
)

db.payments.updateMany(
  { status: "CONFIRMED", appliedAt: null },
  [{ $set: { appliedAt: "$updatedAt" } }]
)

db.locations.find({}, {
  code: 1,
  agentBaseUrl: 1,
  inboundId: 1,
  entryHost: 1,
  entryPort: 1,
  reality: 1,
  isActive: 1
})

db.userdevices.createIndex({ userId: 1, status: 1 })
db.userdevices.createIndex({ uuid: 1 }, { unique: true })
db.userdevices.createIndex({ subId: 1 }, { unique: true })
```

У каждой активной локации должны быть реальные Reality-значения:

```text
reality.publicKey
reality.shortId
reality.sni
```

Не должно быть плейсхолдеров вида `<PublicKey from 3x-ui>`.

## API

Health:

```http
GET /health
```

Публичные тарифы:

```http
GET /plans
GET /plans/:code
```

Подписка:

```http
GET /sub/:subId
GET /sub/:subId?raw=1
```

Обычный браузер получает HTML-страницу. `?raw=1` возвращает base64 subscription payload для VPN-клиентов.

Пользователи:

```http
POST /internal/users/telegram/upsert
GET  /internal/users/by-telegram/:telegramId
GET  /internal/users/by-telegram/:telegramId/state
GET  /internal/users/by-telegram/:telegramId/subscription-summary
GET  /internal/users/by-telegram/:telegramId/full
GET  /internal/users/by-telegram/:telegramId/balance
POST /internal/users/by-telegram/:telegramId/balance/set
GET  /internal/users/:userId
```

Платежи:

```http
POST /internal/payments/create
POST /internal/payments/device-addon/create
GET  /internal/payments/:transactionId/status
POST /webhooks/platega/payment-status
```

VPN:

```http
GET  /internal/vpn/locations
GET  /internal/vpn/by-telegram/:telegramId
GET  /internal/vpn/by-telegram/:telegramId/devices
POST /internal/vpn/by-telegram/:telegramId/devices
POST /internal/vpn/by-telegram/:telegramId/devices/:deviceId/rotate
POST /internal/vpn/by-telegram/:telegramId/devices/:deviceId/revoke
POST /internal/vpn/by-telegram/:telegramId/reprovision
POST /internal/vpn/by-telegram/:telegramId/deprovision
GET  /internal/vpn/by-telegram/:telegramId/preview/:locationCode
```

Локации:

```http
GET   /internal/locations
GET   /internal/locations?includeInactive=1
GET   /internal/locations/:code
GET   /internal/locations/:code?includeSecret=1
POST  /internal/locations
PATCH /internal/locations/:code
PATCH /internal/locations/:code/active
```

## Логика Платежей

Покупка или продление тарифа:

```bash
curl -X POST http://159.194.205.153:3000/internal/payments/create \
  -H "Content-Type: application/json" \
  -d '{"telegramId":1234567819,"planCode":"1m"}'
```

Покупка дополнительных устройств:

```bash
curl -X POST http://159.194.205.153:3000/internal/payments/device-addon/create \
  -H "Content-Type: application/json" \
  -d '{"telegramId":1234567819,"deviceSlots":2}'
```

Как работает баланс:

- Если баланса хватает полностью: платеж сразу `CONFIRMED`, `providerAmount=0`, ссылка Platega не нужна.
- Если баланса хватает частично: баланс списывается, Platega-платеж создается только на остаток.
- Если баланса нет: Platega-платеж создается на полную сумму.
- Если после частичного списания Platega не создала платеж: списанная часть возвращается на баланс.

Пример платежа:

```json
{
  "amount": 149,
  "balanceAmount": 50,
  "providerAmount": 99,
  "status": "PENDING",
  "appliedAt": null
}
```

`appliedAt` нужен, чтобы один и тот же подтвержденный платеж не применился два раза при повторном webhook/sync.

## Логика Устройств

Каждый активный тариф включает `includedDevices`, обычно `3`.

Дополнительные устройства хранятся в `subscriptionaddons` и действуют до конца текущей подписки. Это не дополнительные подключения к одной ссылке, а дополнительные слоты для создания отдельных устройств.

Итоговый лимит:

```text
deviceLimit = plan.includedDevices + active extra_device_slots
```

Фактическая модель доступа:

- одно активное устройство = один документ `userdevices`;
- у каждого устройства свой `uuid`, `subId`, `email` и subscription URL;
- в 3x-ui каждое устройство создается отдельным client;
- для каждого client отправляется `limitIp=1`, чтобы одна ссылка не использовалась как общий доступ;
- backend не даст создать больше активных устройств, чем разрешает `deviceLimit`.

Если пользователь распространил ссылку или она утекла, не нужно удалять весь аккаунт. Нужно ротировать конкретное устройство через endpoint `rotate`. После ротации старый `subId` возвращает `404`, старый `uuid` удаляется из 3x-ui, а пользователь получает новую subscription URL.

Создать устройство:

```bash
curl -X POST http://159.194.205.153:3000/internal/vpn/by-telegram/1234567819/devices \
  -H "Content-Type: application/json" \
  -d '{"name":"iPhone","platform":"ios"}'
```

Список устройств:

```bash
curl http://159.194.205.153:3000/internal/vpn/by-telegram/1234567819/devices
```

Ротация утекшей ссылки:

```bash
curl -X POST http://159.194.205.153:3000/internal/vpn/by-telegram/1234567819/devices/<deviceId>/rotate
```

Отзыв устройства:

```bash
curl -X POST http://159.194.205.153:3000/internal/vpn/by-telegram/1234567819/devices/<deviceId>/revoke
```

## Управление Локациями

Создать локацию:

```bash
curl -X POST http://159.194.205.153:3000/internal/locations \
  -H "Content-Type: application/json" \
  -d '{
    "code": "nl",
    "title": "Netherlands",
    "flag": "NL",
    "agentBaseUrl": "http://194.146.223.63:8081",
    "agentSecret": "SECRET_FROM_AGENT_ENV",
    "agentServiceName": "main-backend",
    "inboundId": 1,
    "entryHost": "194.146.223.63",
    "entryPort": 443,
    "reality": {
      "publicKey": "REAL_PUBLIC_KEY_FROM_3XUI",
      "shortId": "b4d2",
      "sni": "www.cloudflare.com",
      "fingerprint": "chrome"
    },
    "flow": "xtls-rprx-vision",
    "network": "tcp",
    "sortOrder": 1,
    "isActive": true
  }'
```

Обновить Reality-параметры:

```bash
curl -X PATCH http://159.194.205.153:3000/internal/locations/nl \
  -H "Content-Type: application/json" \
  -d '{
    "reality": {
      "publicKey": "NEW_PUBLIC_KEY",
      "shortId": "b4d2",
      "sni": "www.cloudflare.com",
      "fingerprint": "chrome"
    }
  }'
```

Выключить или включить локацию:

```bash
curl -X PATCH http://159.194.205.153:3000/internal/locations/nl/active \
  -H "Content-Type: application/json" \
  -d '{"isActive":false}'
```

## End-to-End Проверка

Переменные:

```bash
MAIN=http://159.194.205.153:3000
TG=1234567819
```

Health:

```bash
curl $MAIN/health
```

Создать или обновить пользователя:

```bash
curl -X POST $MAIN/internal/users/telegram/upsert \
  -H "Content-Type: application/json" \
  -d '{"telegramId":1234567819,"username":"test_user","firstName":"Test","lastName":"User"}'
```

Выставить баланс по `telegramId`:

```bash
curl -X POST $MAIN/internal/users/by-telegram/$TG/balance/set \
  -H "Content-Type: application/json" \
  -d '{"amount":500,"currency":"RUB","reason":"test balance"}'
```

Купить тариф с баланса:

```bash
curl -X POST $MAIN/internal/payments/create \
  -H "Content-Type: application/json" \
  -d '{"telegramId":1234567819,"planCode":"1m"}'
```

Ожидаемый результат, если баланса хватает:

```json
{
  "status": "CONFIRMED",
  "balanceAmount": 149,
  "providerAmount": 0,
  "redirectUrl": ""
}
```

Создать или обновить VPN-устройства в 3x-ui:

```bash
curl -X POST $MAIN/internal/vpn/by-telegram/$TG/reprovision
curl $MAIN/internal/vpn/by-telegram/$TG
```

Посмотреть устройства:

```bash
curl $MAIN/internal/vpn/by-telegram/$TG/devices
```

Создать второе устройство:

```bash
curl -X POST $MAIN/internal/vpn/by-telegram/$TG/devices \
  -H "Content-Type: application/json" \
  -d '{"name":"Android phone","platform":"android"}'
```

Полная карточка пользователя:

```bash
curl "$MAIN/internal/users/by-telegram/$TG/full?paymentsLimit=5"
```

Купить дополнительные устройства:

```bash
curl -X POST $MAIN/internal/payments/device-addon/create \
  -H "Content-Type: application/json" \
  -d '{"telegramId":1234567819,"deviceSlots":2}'
```

Проверить лимит устройств:

```bash
curl $MAIN/internal/users/by-telegram/$TG/subscription-summary
curl $MAIN/internal/vpn/by-telegram/$TG/devices
curl -X POST $MAIN/internal/vpn/by-telegram/$TG/reprovision
```

Ожидаемо:

```json
{
  "devices": {
    "included": 3,
    "extra": 2,
    "limit": 5
  }
}
```

Проверить подписку:

```bash
curl -I -H "Accept: text/html" $MAIN/sub/<subId>
curl -s "$MAIN/sub/<subId>?raw=1" | base64 -d
```

Raw-ответ должен содержать валидные `vless://` ссылки с реальными `pbk` и `sid`.

Проверить ротацию утекшей ссылки:

```bash
OLD_SUB=<oldSubId>
DEVICE_ID=<deviceId>

curl -X POST $MAIN/internal/vpn/by-telegram/$TG/devices/$DEVICE_ID/rotate
curl -i $MAIN/sub/$OLD_SUB
```

Ожидаемо: старый `subId` возвращает `404`, а в ответе rotate есть новый `device.subscriptionUrl`.

## Проверка Безопасности MongoDB

На сервере MongoDB:

```bash
ss -ltnp | grep 27017
```

Безопасный вариант:

```text
127.0.0.1:27017
```

Опасный вариант:

```text
0.0.0.0:27017
```

Проверить конфиг:

```bash
grep -n "bindIp\|authorization" /etc/mongod.conf
```

Рекомендуемо:

```yaml
net:
  bindIp: 127.0.0.1

security:
  authorization: enabled
```

Проверить firewall:

```bash
ufw status
```

Порт `27017` не должен быть открыт наружу.

С другого сервера:

```bash
nc -vz 159.194.205.153 27017
```

Ожидаемо: timeout или refused. Если подключение успешно, MongoDB доступна извне.

## Операционные Заметки

- Internal API сейчас импортирует `internalAuth`, но большинство internal routes пока им не закрыты. Перед продом это нужно исправить.
- MongoDB должна слушать только localhost или приватную сеть.
- Все утекшие Platega, agent и Mongo-секреты нужно ротировать.
- `subId` является bearer-доступом к VPN-подписке. Любой, кто знает `/sub/:subId`, может импортировать VPN.
- Если subscription URL утекла, используй `POST /internal/vpn/by-telegram/:telegramId/devices/:deviceId/rotate`. Старый `subId` перестанет работать, старый `uuid` будет удален из 3x-ui.
- Во внешних/admin API используем `telegramId`; Mongo `_id` остается внутренним ключом связей.

## Логи

Main backend:

```bash
pm2 logs --lines 150
```

Agent:

```bash
pm2 logs vpn-agent --lines 150
```

Типовые ошибки:

- `Parse Error: Invalid HTTP version`: неверный HTTP/HTTPS протокол между agent и 3x-ui.
- `Hostname/IP does not match certificate`: `XUI_BASE_URL` не совпадает с host/IP сертификата 3x-ui.
- `ECONNREFUSED :8081`: main backend не может достучаться до location agent.
- `Add client error`: agent дошел до 3x-ui, но 3x-ui отклонил операцию.
