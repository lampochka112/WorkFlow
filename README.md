# WorkFlow — канбан-трекер задач
 
Небольшое full-stack приложение: регистрация, вход и личная доска задач (К выполнению → В работе → Готово). Проект доведён до production-ready состояния: запуск одной командой, E2E-тесты критических путей, проверка доступности, документированная архитектура.
 
> **Demo:** `<ВСТАВЬТЕ_URL_ДЕМО>` · **Видео (5 мин):** `<ВСТАВЬТЕ_ССЫЛКУ>` · **Демо-вход:** `demo@workflow.example` / `Demo12345!`
 
![Доска задач](docs/screenshots/02-board.png)
 
> Сайт проекта: [`docs/index.html`](docs/index.html). Для GitHub Pages: Settings → Pages → Branch `main`, папка `/docs`.
 
## Проблема
 
Личные задачи теряются в заметках и мессенджерах. Нужен минимальный инструмент, где у каждого человека своя изолированная доска, данные хранятся надёжно, а интерфейс работает с клавиатуры и экранным диктором.
 
## Решение
 
- аккаунты с безопасным хранением паролей (bcrypt) и сессией в `HttpOnly`-cookie;
- REST API для задач с валидацией и проверкой владельца на каждом запросе;
- доска из трёх колонок; перенос задач кнопками (вместо drag-and-drop — осознанный выбор ради доступности);
- PostgreSQL как единственный источник правды, схема с `CHECK`-ограничениями и индексом под основной запрос.
 
## Стек
 
| Слой | Технологии |
|---|---|
| Backend | Node.js 20, Express 4, `pg`, bcryptjs, jsonwebtoken, helmet, express-rate-limit |
| Frontend | HTML + CSS + vanilla JS (без сборки) |
| БД | PostgreSQL 16 |
| Инфраструктура | Docker, Docker Compose, GitHub Actions |
| Тесты | Playwright (E2E), @axe-core/playwright (a11y) |
 
## Быстрый старт (Docker)
 
Нужны только Docker и Node.js 20+ (Node — лишь для генерации `.env`).
 
```bash
git clone https://github.com/lampochka112/workflow.git workflow && cd workflow
node scripts/setup-env.js        # создаёт .env со случайными секретами
docker compose up --build        # приложение + PostgreSQL
```
 
Откройте <http://localhost:3000> и войдите демо-аккаунтом. Проверка работоспособности: `curl localhost:3000/healthz` → `{"status":"ok"}`.
 
Остановка: `docker compose down` (данные сохраняются), полный сброс: `docker compose down -v`.
 
## Запуск без Docker (разработка)
 
```bash
npm ci
# нужен локальный PostgreSQL, создайте БД и пользователя
export DATABASE_URL=postgres://user:pass@localhost:5432/workflow
export JWT_SECRET=$(openssl rand -hex 32)
export SEED_DEMO=true
npm run dev
```
 
## Конфигурация
 
Вся конфигурация — через переменные окружения (см. `.env.example`). Приложение **не стартует** без `DATABASE_URL` и достаточно длинного `JWT_SECRET`; значений по умолчанию для секретов нет.
 
| Переменная | Назначение | По умолчанию |
|---|---|---|
| `DATABASE_URL` | строка подключения к PostgreSQL | — (обязательна) |
| `JWT_SECRET` | секрет подписи сессий, ≥ 32 символов | — (обязателен) |
| `COOKIE_SECURE` | `true` за HTTPS | `false` |
| `SEED_DEMO` | создать демо-аккаунт при старте | `false` (в compose — `true`) |
| `AUTH_RATE_MAX` | лимит запросов `/api/auth` / 15 мин / IP | `50` |
| `PORT` | порт HTTP | `3000` |
 
Демо-аккаунт публичный и содержит только вымышленные данные. Для боевого развёртывания задайте `SEED_DEMO=false`.
 
## API
 
| Метод | Путь | Описание |
|---|---|---|
| POST | `/api/auth/register` | регистрация |
| POST | `/api/auth/login` | вход |
| POST | `/api/auth/logout` | выход |
| GET | `/api/me` | текущий пользователь |
| GET / POST | `/api/tasks` | список / создание |
| PATCH / DELETE | `/api/tasks/:id` | изменение / удаление (только своих) |
| GET | `/healthz` | проверка приложения и БД |
 
## Архитектура
 
Кратко: браузер → Express (статика + REST) → PostgreSQL. Подробно, с диаграммой и потоками данных — в [ARCHITECTURE.md](ARCHITECTURE.md). Принятые компромиссы — в [TRADEOFFS.md](TRADEOFFS.md).
 
## Тестирование
 
```bash
npm ci
npx playwright install chromium
# приложение и БД должны быть запущены (docker compose up -d), затем:
BASE_URL=http://localhost:3000 npm run test:e2e
```
 
E2E (Playwright) покрывают: регистрацию/вход/выход, сохранение сессии, неверный пароль, создание → перенос → удаление задачи, персистентность после перезагрузки, XSS в названии, изоляцию данных между пользователями, 401 без сессии, заголовки безопасности и флаги cookie, валидацию, управление только с клавиатуры (с проверкой фокуса) и автоматический axe-аудит WCAG 2.1 AA форм и доски.
 
CI (`.github/workflows/ci.yml`) на каждый push/PR: поиск секретов → E2E с PostgreSQL → сборка и запуск Docker Compose.
 
## Доступность
 
Skip-link, `label` у каждого поля, `role="alert"` для ошибок, `aria-live` для объявления действий («Задача перенесена в …»), управление фокусом после действий, видимый `:focus-visible`, `prefers-reduced-motion`. Чек-лист — в [AUDIT.md](AUDIT.md).
 
## Производительность
 
Замеры и методика — в [PERFORMANCE.md](PERFORMANCE.md). Воспроизвести: `npm run perf`.
 
## Безопасность
 
bcrypt для паролей; `HttpOnly` + `SameSite=Strict` cookie; параметризованные SQL-запросы; CSP и прочие заголовки через helmet; rate limit на аутентификацию; проверка владельца в каждом запросе к задачам; рендер через `textContent` (нет `innerHTML`); контейнер работает не от root; секреты не хранятся в репозитории (`npm run check:secrets`).
 
## Сложные места
 
1. **Изоляция данных.** Каждый запрос к `tasks` содержит `user_id` из проверенной сессии; чужие id дают `404`, а не `403` (не раскрываем существование). Покрыто E2E-тестом с двумя пользователями.
2. **Динамический `PATCH`.** SQL собирается из белого списка полей после валидации, значения — только через параметры.
3. **Фокус и объявления для screen reader.** После перерисовки доски фокус возвращается на перенесённую карточку, `aria-live` объявляет результат.
4. **Старт в Docker.** Приложение ждёт готовности БД (healthcheck + повторные попытки) и применяет идемпотентную схему сам.
 
## Структура
 
```
src/        сервер (app, auth, tasks, db, config)
public/     фронтенд (index.html, app.js, styles.css)
db/         schema.sql
scripts/    setup-env, seed, perf, screenshots, check-secrets, release
tests/e2e/  Playwright-тесты
docs/       скриншоты
```
 
## Что дальше
 
Пагинация и поиск, редактирование описания в UI, миграции через инструмент (node-pg-migrate), серверные сессии с возможностью отзыва, метрики Prometheus.
 
## Релиз
 
`npm run release -- v1.0.0` проверяет, что вы на чистой `main`, прогоняет проверку секретов и E2E, создаёт и публикует тег.
 
Лицензия: MIT.
 
