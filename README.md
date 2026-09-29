# Simplified 3 — expert

Мобильное приложение для ставок на киберспортивные матчи. Django REST API бэкенд + React Native (Android) мобильное приложение.

## Документация

- **[docs/SPEC.md](docs/SPEC.md)** — спецификация: что представляет собой продукт в текущем виде. Модель данных, контракт API, бизнес-правила, экраны с точными размерами, интеграция с PandaScore, развёртывание. Самодостаточна — по ней можно собрать эквивалентное приложение, не читая код.
- [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) — журнал требований и решений: как проект к этому виду пришёл, какие варианты отвергнуты и почему, какие баги найдены. Отвечает на «почему», а не на «что».
- [docs/PLAN.md](docs/PLAN.md) — план этапов.

## Структура проекта

```
expertgg/
├── backend/   Django + Django REST Framework
└── mobile/    React Native (TypeScript)
```

## Технологии

- **Backend**: Python 3, Django 6, Django REST Framework, django-cors-headers, TokenAuthentication
- **Mobile**: React Native 0.87 (TypeScript, New Architecture), React Navigation 7, axios, AsyncStorage
- **E2E-тесты**: Detox + Page Object Model (`mobile/e2e/`)

---

## Backend — запуск

Требования: Python 3.10+.

```bash
cd backend
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # при необходимости отредактируйте SECRET_KEY
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Сервер поднимется на `http://127.0.0.1:8000`. Админка — `http://127.0.0.1:8000/admin/`.

### API

| Метод | URL | Описание |
|---|---|---|
| POST | `/api/auth/login/` | Логин (`username`/`email` + `password`) → `{ "token": "..." }` |
| POST | `/api/auth/logout/` | Логаут (требует токен) |
| GET | `/api/matches/` | Список матчей |
| GET | `/api/leaderboard/` | Топ игроков (`username`, `balance`), сортировка по убыванию `balance` |
| GET | `/api/bets/` | Мои ставки (требует токен) |

Авторизация запросов: заголовок `Authorization: Token <token>`.

### Модели

- **User** — кастомная модель на основе Django `AbstractUser` (`username`, `email`, `password`) + `balance` (Integer, default 0)
- **Match** — `team1_name`, `team2_name`, `game_name`, `status` (`pending`/`active`/`finished`), `created_at`
- **Bet** — `user` (FK), `match` (FK), `predicted_winner`, `amount`, `result` (`win`/`lose`/`pending`), `created_at`

Все модели зарегистрированы в Django Admin.

---

## Mobile — запуск

Требования: **Node.js 22.13+** (в файле [mobile/.nvmrc](mobile/.nvmrc); если используете `nvm`, выполните `nvm use` в папке `mobile`), Android Studio + Android SDK (platform 37, build-tools 37.0.0, NDK 27.1.12297006 — их можно поставить через SDK Manager в Android Studio), запущенный эмулятор Android или подключённое устройство.

```bash
cd mobile
nvm use          # если используете nvm — переключит на Node 22
npm install       # postinstall автоматически применит патчи из patches/ (patch-package)
npm run android
```

Metro bundler можно запустить отдельно командой `npm start`.

### Какой бэкенд использует сборка

Адрес API выбирает `resolveBaseUrl()` в [mobile/src/config/index.ts](mobile/src/config/index.ts):

| сборка | адрес бэкенда |
| --- | --- |
| debug (`npm run android`) | `http://10.0.2.2:8000` — хост-машина изнутри эмулятора |
| release (`npm run build:apk`) | адрес боевого сервера, зашитый в `PRODUCTION_API_URL` — **сервер выведен из эксплуатации**, такая сборка работать не будет |
| release для Detox (`npm run e2e:build`) | `http://10.0.2.2:8000` |

Переопределить можно переменной окружения `EXPERTGG_API_URL` — она подставляется в JS-бандл **на этапе сборки** (в React Native нет `process.env` во время работы приложения), поэтому после её изменения бандл надо пересобрать. Так, для физического устройства в одной сети с ноутбуком:

```bash
cd mobile
EXPERTGG_API_URL=http://192.168.1.10:8000 npm start --reset-cache
```

и бэкенд при этом должен слушать не только localhost: `python manage.py runserver 0.0.0.0:8000`.

### Сборка APK

Релизный APK (JS-бандл встроен внутрь, Metro не нужен):

```bash
cd mobile && npm run build:apk
```

Результат — `mobile/build/Grabovskaya-2.0.apk` (имя собирается из `displayName` в `app.json` и `versionName` в `android/app/build.gradle`). Если в окружении осталась переменная `EXPERTGG_API_URL` (её выставляют сборки Detox), скрипт **откажется собирать** — иначе APK для сдачи молча уехал бы смотреть на локальную машину. Подсказку с двумя вариантами команды он печатает сам. Отдельно предупреждает, если подпись идёт debug-ключом.

Отладочный APK, если нужен: `cd mobile/android && ./gradlew assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`.

#### Релизный ключ подписи

Без своего keystore сборка подписывается debug-ключом — APK устанавливается и работает, но это не релизная подпись. Свой ключ создаётся один раз (пароль придумайте свой, запомните — восстановить его нельзя):

```bash
keytool -genkeypair -v -storetype PKCS12 -keystore ~/expertgg-upload.keystore -alias expertgg-upload -keyalg RSA -keysize 2048 -validity 10000
```

Затем в `~/.gradle/gradle.properties` (файл **вне репозитория** — пароли не должны попасть в git):

```properties
EXPERTGG_UPLOAD_STORE_FILE=/Users/<вы>/expertgg-upload.keystore
EXPERTGG_UPLOAD_STORE_PASSWORD=<пароль хранилища>
EXPERTGG_UPLOAD_KEY_ALIAS=expertgg-upload
EXPERTGG_UPLOAD_KEY_PASSWORD=<пароль ключа>
```

После этого `npm run build:apk` подпишет APK этим ключом; если свойств нет, [mobile/android/app/build.gradle](mobile/android/app/build.gradle) откатывается на debug-подпись, чтобы сборка не ломалась на чистом клоне и в CI.

### Экраны

1. **SignIn** — вход по email/паролю
2. **Play** (таб) — пустое состояние "No Matches"
3. **History** (таб) — пустое состояние "No History"
4. **Leaderboard** (таб «Leaders») — список игроков из `/api/leaderboard/`
5. **Account** (таб) — кнопка "Log out"

Токен авторизации хранится в `AsyncStorage` и подставляется автоматически во все запросы через axios-интерцептор ([mobile/src/api/client.ts](mobile/src/api/client.ts)).

---

## E2E-тесты (Detox + Page Object Model)

Тесты лежат в [mobile/e2e/](mobile/e2e/): `pages/` — объекты экранов (Page Object Model, по одному классу на экран + отдельный `TabBar`), `auth-flow.e2e.js` — сценарий полного флоу (логин → навигация по табам → логаут). Все `testID` вынесены в единый реестр [mobile/src/testIDs.ts](mobile/src/testIDs.ts), который используют и компоненты приложения, и Page Object-классы — исключает рассинхронизацию.

Перед запуском засейте тестовых пользователей на бэкенде:

```bash
cd backend && source venv/bin/activate && python manage.py seed_e2e
```

Затем на запущенном эмуляторе `Pixel_4_API_35` (имя задано в [mobile/.detoxrc.js](mobile/.detoxrc.js)):

```bash
cd mobile
npm run e2e:build   # сборка release + androidTest APK
npm run e2e:test    # прогон тестов
```

**Важно:** конфигурация использует **release**-сборку, а не debug — в debug-сборке живое подключение к Metro (live reload) держит JS-поток «занятым» с точки зрения Espresso IdlingResource, из-за чего тесты не могут дождаться готовности приложения (известная особенность Detox). Release-сборка зашивает JS-бандл статически и не имеет этой проблемы.

Полный флоу приложения (логин по email, переключение всех вкладок, живые данные лидерборда, логаут) уже вручную проверен на этой сборке — см. историю разработки; сам `detox test` в некоторых песочницах с ограничениями по adb-туннелированию WebSocket может не устанавливать соединение с инструментированным процессом — это ограничение окружения запуска, не приложения.

### Отправка результатов в Qase TestOps

Тесты в `auth-flow.e2e.js` привязаны к тест-кейсам проекта [EE в Qase](https://app.qase.io/project/EE) через `qase(id, title)` из `jest-qase-reporter` — какие кейсы автоматизированы (и почему остальные пока нет — в основном из-за отсутствия у Detox нативных матчеров на цвет/тинт), смотри в самом файле теста и в описаниях кейсов в Qase.

1. Скопируй `mobile/.env.example` в `mobile/.env` (файл в `.gitignore`, не коммитится) и впиши токен, созданный на https://app.qase.io/user/api/token.
2. Прогони с отправкой результатов:

```bash
cd mobile
npm run e2e:test:qase
```

Без `QASE_MODE=testops` (обычный `npm run e2e:test`) тесты выполняются локально, ничего никуда не отправляется.

---

## Быстрая проверка бэкенда без мобилки

```bash
curl -X POST http://127.0.0.1:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"username":"<ваш_superuser>","password":"<пароль>"}'

curl http://127.0.0.1:8000/api/leaderboard/
```

---

## Развёртывание на сервере

Во время работы над проектом backend был развёрнут на облачном сервере
(Ubuntu 24.04, `gunicorn` под systemd на порту 80, `DEBUG=False`, статика
через `whitenoise`) — там же работали админка и автообновление матчей.
**Сервер выведен из эксплуатации после сдачи проекта**, поэтому адресов и
команд подключения здесь больше нет: запускайте backend локально по
инструкции выше.

Обновление кода на таком сервере сводилось к `rsync` каталога `backend/`,
установке зависимостей, `migrate`, `collectstatic` и перезапуску сервиса.

### Автообновление матчей из PandaScore каждые 10 минут

Список матчей и их статус в админке не обновляются сами по себе — `manage.py
sync_matches` тянет их из PandaScore только когда его кто-то/что-то вызывает.
Ручной вызов — кнопка **"Sync matches now"** на странице списка матчей в
админке (`/admin/betting/match/`). Автоматический — запись в cron, которая
настраивается один раз:

```
*/10 * * * * cd <каталог проекта>/backend && venv/bin/python manage.py sync_matches >> sync_matches.log 2>&1
```

Требует настоящего `PANDASCORE_API_KEY` в `.env` — без него и кнопка, и cron
честно сообщают об этом (в админке — красным баннером, в `sync_matches.log` —
той же строкой), а не падают с невнятным 401. Лог стоит держать доступным
только владельцу: в него попадают сообщения об ошибках внешнего API.

Интервал определяет, насколько быстро после конца матча рассчитываются
ставки: пока синк не увидел `finished` и победителя, ставки остаются
`pending`. 10 минут выбраны как компромисс — при ~15 запросах на один синк
это ~90 запросов в час против лимита free-тарифа в 1000.

Отдельная страница фида иногда отвечает 500. Такая страница
перезапрашивается (`PAGE_ATTEMPTS = 3`, пауза 2 и 4 секунды), и только если
все попытки исчерпаны — синк идёт дальше с тем, что успел собрать, а не
падает целиком. Ошибки 4xx не перезапрашиваются: неверный токен от повтора
не починится. Без ретраев разовый сбой на **первой** странице
`/matches/past` означал, что за этот цикл не обработалось ни одного
завершённого матча и результаты уезжали на весь интервал.
