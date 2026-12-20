# img2prompt — Archive Handoff Context

**Дата упаковки:** 2026-12-20  
**Проект в Hub:** `🧬 img2prompt` (`🚀 Сервисы и боты` / `core`, 🟢 `green`)  
**Узлы:** `[NAS]` (`PRIMARY`), `[LAPTOP]` (`SECONDARY`), `[GPU_PC]` (`LEGACY`)  
**Репозитории:** приватный Forgejo `oxotn1k/img2prompt` ↔ зеркало GitHub `lstunn25ai/img2prompt` (`main`, идентичный SHA)  
**Инфраструктура секретов:** Infisical `img2prompt` (`🔑 16` ключей, значения вне Git)

> Документ полностью переносим: не содержит физических путей ОС, IPv4-адресов, токенов, webhook-ключей или личных числовых идентификаторов.

---

## 1. Итоги аудита и состояние версий

При ревизии проекта найдены 4 копии и удалённый GitHub-репозиторий:

- **GitHub `lstunn25ai/img2prompt` (`main @ dbe0261`, 2026-10-13):** актуальная боевая база с фиксом heartbeat и `AiohttpSession(timeout=45.0)`. Успешный CI/GHCR-прогон.
- **`[LAPTOP]` worktree:** соответствовал `dbe0261` (плюс неотслеживаемый исторический handoff-файл).
- **`[NAS]` серверная копия:** находилась на `6e0b780` (отстаёт на 3 коммита), при этом прод-контейнер `vision_bot` использует предсобранный GHCR-образ `main`.
- **`[LAPTOP]` и `[GPU_PC]` старые папки:** обе на `eaf323f` (2026-07-15, до фиксов `httpx`, альбомов и heartbeat); внутри лежат локальные файлы окружения с `16` ключами (в Git не попадают).
- **Forgejo `oxotn1k/img2prompt`:** отсутствовал (`404`), создан при архивации.

Все живые папки оставлены без изменений (Zero-Mutation). Упаковка выполнена через чистый staging-клон от `main @ dbe0261`.

---

## 2. Хронология ключевых инженерных решений (5 сессий)

1. **Базовая платформа и безопасность вложений (2026-07-15):**
   - Созданы `Dockerfile`, `docker-compose.yml` (серверный код) и `gh_docker-compose.yml` (GHCR-образ).
   - Внедрено сохранение JPEG-превью (`≤ 300 px`, EXIF-ориентация, белый фон для прозрачности, MD5-дедупликация).
   - Добавлены основной/резервный шлюз и контрактные тесты.
2. **Сессия 1 — Инициализация и граф Graphify (2026-09-29):**
   - Поднят локальный граф кода (`78` узлов, `109` связей, `13` сообществ).
   - Проведена связка с `🧬 Forgejio` Hub и Obsidian Wiki.
3. **Сессия 2 — CrashLoop, Docker Socket и GitOps (2026-09-29):**
   - Зафиксирован `httpx` в `requirements.txt` (устранён `ModuleNotFoundError`).
   - Перезапуск контейнера переведён с `os.system("docker restart ...")` на Docker Engine API через `/var/run/docker.sock`.
   - Добавлены `normalize_proxy_url()` (`mimoho` → `mihomo`, `20171` → `20170`) и стартовый `ensure_active_proxy_or_failover()`.
   - Настроен GitOps webhook Portainer + `pull_policy: always`.
4. **Сессия 3 — Альбомы с иллюстрациями без текста (2026-09-29):**
   - `perform_ocr` возвращает `(None, image_bytes)` вместо пропуска файла.
   - Восстановлен полный fallback моделей `google/gemini-2.5-flash` → `openai/gpt-4o-mini`.
   - Превью сохраняются для всех картинок батча; в заметке добавляется `[Изображение без текста]`.
5. **Сессия 4 — Устойчивость к TCP Reset (`ClientOSError`) (2026-09-29):**
   - Добавлены 3-кратные retry на скачивание `bot.download()`, отправку статуса и `send_long_message`.
   - Заметка гарантированно пишется в `SAVE_PATH` **до** отправки текста в Telegram.
6. **Сессия 5 — Ликвидация «засыпания» бота и переход на Mihomo (2026-10-13):**
   - Добавлен `polling_timeout=20` в `dp.start_polling(bot, polling_timeout=20)`.
   - Зафиксирован `AiohttpSession(timeout=45.0)` (`float` секунд).
   - Основным шлюзом в Stack 104 назначен `http://mihomo:7890`, резервным — `http://bot_vpn_core:20170`.

---

## 3. Санитизация и безопасность

- При аудите обнаружено попадание реального Portainer Webhook URL в `PROJECT_LOG.md` и `docs/context/img2prompt (Initialization, Gateway Failover and Auto-pulling) - Context.md`.
- В текущем коммите оба файла очищены: URL заменён на плейсхолдер `https://portainer.bro525.ru/api/stacks/webhooks/<PORTAINER_WEBHOOK_TOKEN>`.
- Проверка видимости GitHub: репозиторий оставлен в текущем режиме, чтобы не нарушать анонимный `docker pull` из GHCR в Portainer Stack 104 (`pull_policy: always`).
- **Обязательное ручное действие:** перевыпустить Webhook URL в Portainer Stack 104 и обновить GitHub Secret `PORTAINER_WEBHOOK_URL` (поскольку старый URL остался в ранней истории коммитов).

---

## 4. Configuration Migration (как развернуть заново)

1. Клонировать `oxotn1k/img2prompt` (Forgejo) или `lstunn25ai/img2prompt` (GitHub).
2. Получить значения **16 ключей** из Infisical (проект `img2prompt`):
   `BOT_TOKEN`, `PAID_KEY`, `ADMIN_ID`, `APP_PATH`, `SAVE_PATH`, `ATTACHMENTS_PATH`, `BOT_IMAGE`, `IMAGE_TAG`, `PRIMARY_PROXY_URL`, `RESERVE_PROXY_URL`, `HTTP_PROXY`, `HTTPS_PROXY`, `CONTAINER_NAME`, `DOCKER_SOCKET_PATH`, `APPLICATION_NETWORK`, `PROXY_NETWORK`.
3. В Portainer Stack 104 (`github_img2bot`) использовать `gh_docker-compose.yml` с передачей переменных через Environment Variables (`Advanced mode`).
4. Убедиться, что контейнер `vision_bot` подключён к внешней сети `vpn_shared` вместе с `mihomo` (`:7890`) и `bot_vpn_core` (`:20170`), и смонтирован `/var/run/docker.sock`.
5. Проверить тесты локально (без установки глобальных пакетов):
   `python -B -m unittest discover -s tests -v` (ожидаемо **30/30 OK**).

---

## 5. Runbook диагностики

- **Контейнер `vision_bot` в `restarting`/`exited`:** проверить логи на `ModuleNotFoundError` (пропуск пакета в `requirements.txt`) или `ClientHttpProxyError` (доступность `mihomo:7890` / `bot_vpn_core:20170` в сети `vpn_shared`).
- **Маркеры здорового старта:** `Текущий шлюз ... валиден`, `HTTP/1.1 200 OK` от OpenRouter, `Run polling for bot @img2prompt_25_bot`.
- **Не работает кнопка рестарта:** проверить bind-mount `/var/run/docker.sock:/var/run/docker.sock` и переменную `CONTAINER_NAME=vision_bot`.
- **Не сохраняются заметки/превью:** проверить права на `SAVE_PATH` и `ATTACHMENTS_PATH` (`umask 0`, `chmod 0o666`).

---

## 6. Следующие шаги (Backlog)

1. Перевыпустить Webhook URL в Portainer Stack 104 и обновить `PORTAINER_WEBHOOK_URL` в GitHub Secrets.
2. Сверить переменные в Infisical `img2prompt` с актуальными боевыми значениями из Portainer Stack 104 (`PRIMARY_PROXY_URL=http://mihomo:7890`, `RESERVE_PROXY_URL=http://bot_vpn_core:20170`).
3. При плановой ревизии `[NAS]`-хоста удалить/обновить устаревшие копии кода на `[NAS]` (`6e0b780`), `[LAPTOP]` (`eaf323f`) и `[GPU_PC]` (`eaf323f`), либо оставить только GHCR-стек.
4. При желании перевести GitHub-репозиторий в приватный режим после настройки авторизации GHCR PAT в Portainer.