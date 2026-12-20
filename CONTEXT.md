# img2prompt — Portable Project Context

> Архивный паспорт проекта для `🧬 Forgejio` Hub и любых агентов на `[LAPTOP]`, `[GPU_PC]`, `[NAS]`.
> Физические пути, IPv4-адреса, числовые ID пользователей и значения секретов намеренно исключены.

## 1. Карточка проекта

| Параметр | Значение |
|---|---|
| Название в Hub | `🧬 img2prompt` |
| Назначение | OCR Vision Telegram-бот (`@img2prompt_25_bot`): распознавание промптов/текста с изображений и альбомов через OpenRouter, сохранение заметок Markdown и JPEG-превью в Obsidian Vault |
| Категория | `🚀 Сервисы и боты` (`core`) |
| Готовность | 🟢 `green` (production на `[NAS]`, Portainer Stack 104, CI + GHCR) |
| Базовая ветка / снимок | `main` (базовый код `dbe0261`, 2026-10-13) |
| Forgejo (приватный) | `oxotn1k/img2prompt` |
| GitHub (зеркало + CI/GHCR) | `lstunn25ai/img2prompt` |
| Деплой | Portainer Git Stack 104 (`github_img2bot`), контейнер `vision_bot`, образ `ghcr.io/lstunn25ai/img2prompt:main` (`pull_policy: always`) |
| Секреты (Infisical) | Проект `img2prompt` (`🔑 16` ключей, значения хранятся только в Infisical и Portainer Env) |
| Каноническая Wiki | `wiki/projects/img2prompt.md` |
| Реестр памяти | `memory/projects.md` (запись `img2prompt`) |

## 2. Стек и зависимости

- **Runtime:** `Python 3.11` (`python:3.11-slim`).
- **Пакеты (`requirements.txt`):** `aiogram`, `python-dotenv`, `pillow`, `aiohttp-socks`, `openai`, `httpx`.
- **Docker / Compose:**
  - `gh_docker-compose.yml` — продакшн-деплой из предсобранного GHCR-образа (`pull_policy: always`, без монтирования исходников).
  - `docker-compose.yml` — резервный серверный вариант с монтированием кода из `APP_PATH`.
  - `Dockerfile` — копирует `bot.py`, `preview_assets.py`, `proxy_routing.py`.
- **CI/CD (`.github/workflows/ci-ghcr.yml`):** `PR`/`push main` → `unittest` + проверка обеих compose-схем → публикация в GHCR → POST на Portainer Webhook (если задан `PORTAINER_WEBHOOK_URL`).
- **Контрактные и модульные тесты:** `30/30 PASS` (`python -B -m unittest discover -s tests -v`).

## 3. Архитектура и ключевые контракты

1. **Только текстовые ответы в Telegram:** бот не отправляет фото/документы обратно и не использует `copy_message` / `forward_message`. Длинные ответы режутся по лимиту `4096` символов и отправляются с 3-кратным retry.
2. **Пакетная обработка альбомов:** ожидание `4.5` с, сохранение **всех** изображений альбома в `ATTACHMENTS_PATH` в виде JPEG-превью (`≤ 300 px`, EXIF-коррекция, белый фон для прозрачности, MD5-дедупликация, права `0o666`). Изображения без текста получают метку `[Изображение без текста]`.
3. **OCR и fallback моделей:** запросы к OpenRouter с приоритетом `google/gemini-2.5-flash` и автоматическим переключением на `openai/gpt-4o-mini` при отказе основной модели.
4. **Стабильность Long Polling (фикс засыпания):** `dp.start_polling(bot, polling_timeout=20)` + `AiohttpSession(timeout=45.0)` (строго `float` секунд для совместимости с `aiogram`). Защищает от тихих сбросов неактивных TCP-сессий в NAT/прокси при длительном простое.
5. **Отказоустойчивая маршрутизация прокси (`proxy_routing.py`):**
   - Основной шлюз (`PRIMARY_PROXY_URL`): `http://mihomo:7890` (сеть `vpn_shared`, проект `vpn_mimoho`).
   - Резервный шлюз (`RESERVE_PROXY_URL`): `http://bot_vpn_core:20170` (сеть `vpn_shared`).
   - Авто-нормализация `normalize_proxy_url()` исправляет исторические опечатки (`mimoho` → `mihomo`, порт `bot_vpn_core:20171` → `20170`).
   - `ensure_active_proxy_or_failover()` проверяет доступность OpenRouter при старте и автоматически переключается на рабочий шлюз.
   - Кнопка администратора «Переключить шлюз» проверяет целевой шлюз перед переключением.
6. **Рестарт контейнера без Docker CLI:** `restart_docker_container()` обращается напрямую к Docker Engine API через смонтированный Unix-сокет `/var/run/docker.sock`.
7. **Права файлов на `[NAS]`:** `os.umask(0)` и права `0o666` для совместимости с Obsidian. Заметки сохраняются в `SAVE_PATH` **до** отправки текста в Telegram.

## 4. Кодовый граф (Graphify)

- Локальный граф проекта: `78` узлов, `109` связей, `13` сообществ (артефакты `graphify-out/` локально не коммитятся; диаграмма архитектуры — `docs/architecture/project-graph.mmd`).
- **Ключевые (God) узлы:**
  - `create_preview_asset()` — нормализация JPEG-превью (`preview_assets.py`).
  - `process_batch_after_delay()` — оркестратор альбомов, OCR, вложений и заметок (`bot.py`).
  - `render_attachment_markdown()` — вики-ссылки и embed для Obsidian (`preview_assets.py`).
  - `build_proxy_endpoints()`, `ProxyEndpoint` — реестр и нормализация шлюзов (`proxy_routing.py`).
  - `activate_proxy()` — проверка и переключение активного прокси (`bot.py`).
  - Тестовые контрактные классы: `PreviewAssetTests`, `ProxyRoutingTests`, `GitHubDeploymentContractTests`, `SourceContractTests`.

## 5. Узлы хранения и роли копий

| Узел | Роль | Назначение и состояние |
|---|---|---|
| `[NAS]` | `PRIMARY` | Production-стек Portainer Stack 104 (`vision_bot`, GHCR `main`) + серверная копия репозитория (отстаёт на 3 коммита от `dbe0261`, прод идёт из GHCR) |
| `[LAPTOP]` | `SECONDARY` | Актуальный рабочий worktree (база `dbe0261` + исторический неотслеживаемый контекст) и устаревшая папка с локальным `credential/.env` (`LEGACY`) |
| `[GPU_PC]` | `LEGACY` | Историческая ранняя сборка (`eaf323f`, до фиксов `httpx`, альбомов и heartbeat) с локальным `credential/.env` |

## 6. Секреты и конфигурация (Infisical)

Значения хранятся только в Infisical (проект `img2prompt`, `🔑 16` ключей) и в Portainer Stack 104 Environment Variables. Имена ключей:

- `BOT_TOKEN` — токен Telegram-бота
- `PAID_KEY` — API-ключ OpenRouter
- `ADMIN_ID` — идентификатор администратора Telegram
- `APP_PATH` — путь к приложению (только для `docker-compose.yml`)
- `SAVE_PATH` — папка Markdown-заметок Obsidian
- `ATTACHMENTS_PATH` — папка вложений/превью Obsidian
- `BOT_IMAGE` — имя GHCR-образа
- `IMAGE_TAG` — тег образа (`main`)
- `PRIMARY_PROXY_URL` — основной HTTP-прокси
- `RESERVE_PROXY_URL` — резервный HTTP-прокси
- `HTTP_PROXY` — совместимый fallback HTTP-прокси
- `HTTPS_PROXY` — совместимый fallback HTTPS-прокси
- `CONTAINER_NAME` — имя контейнера (`vision_bot`)
- `DOCKER_SOCKET_PATH` — путь к Unix-сокету Docker daemon
- `APPLICATION_NETWORK` — внешняя Docker-сеть приложения
- `PROXY_NETWORK` — внешняя Docker-сеть прокси (`vpn_shared`)

> [!IMPORTANT]
> **Рекомендация безопасности:** в ранних коммитах публичного GitHub-репозитория встречался реальный URL вебхука Portainer. В текущей ревизии файлы документации санитизированы, но рекомендуется **перевыпустить (ротировать) Webhook в Portainer Stack 104** и обновить секрет `PORTAINER_WEBHOOK_URL` в GitHub Secrets.

## 7. Смежные зависимости и документация

- Подробный архивный handoff: `docs/context/img2prompt (Archive Handoff) - Context.md`.
- Журнал эволюции и инцидентов: `PROJECT_LOG.md`.
- Архитектурная схема: `docs/architecture/project-graph.mmd`.
- Смежные проекты экосистемы: `vpn_mimoho` (основной шлюз `mihomo:7890`), `obsidionote` / Obsidian Vault (хранилище заметок), `forgejio` (`🧬 Forgejio` Hub).