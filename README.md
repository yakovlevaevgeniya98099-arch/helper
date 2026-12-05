# ToolLens OSINT

**Проверенный каталог OSINT-инструментов + AI-помощник, который анализирует открытые источники и отвечает кратко.**

[![Deploy to GitHub Pages](https://github.com/OWNER/REPO/actions/workflows/pages.yml/badge.svg)](../../actions/workflows/pages.yml)

- **105 инструментов** с Trust Score, статусом и Legal Shield.
- **AI-помощник**: вопрос → веб-источники → краткий ответ со ссылками.
- **8 плейбуков**, **163 разбора**, **24 правовых правила**.
- **Без кейсов** — только каталог, плейбуки и AI.
- Каталог и плейбуки работают офлайн; AI подключается к сети.
- Устанавливается на **iPhone** через Safari → «На экран Домой», без Mac и App Store.

![ToolLens OSINT](public/screenshots/home.png)

## Быстрый старт: GitHub Pages + iPhone

1. Создайте пустой репозиторий на GitHub.
2. Загрузите содержимое этой папки (можно через GitHub Desktop или `git push`).
3. В репозитории: **Settings → Pages → Build and deployment → GitHub Actions**.
4. Дождитесь workflow `Deploy ToolLens OSINT to GitHub Pages`.
5. Откройте `https://<username>.github.io/<repo>/` в **Safari на iPhone**.
6. **Поделиться → На экран Домой**.

Если папка уже инициализирована как git-репозиторий:

```bash
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

Замените `OWNER/REPO` в бейдже выше на свой репозиторий.

Готово: приложение запускается с иконки, работает офлайн для каталога и плейбуков. AI на GitHub Pages использует клиентский fallback (DuckDuckGo IA + GitHub API + AI-модель), потому что GitHub Pages не выполняет серверный код.

## Cloudflare Pages: AI через сервер

Чтобы AI использовал серверный поиск (Bing RSS + чтение страниц + GitHub) и меньше зависел от браузера:

1. В Cloudflare Pages подключите этот репозиторий.
2. **Build output directory:** `public`.
3. **Functions directory:** `functions` (по умолчанию).
4. При необходимости добавьте переменные:
   - `LLM_API_KEY` — ключ OpenAI-совместимого провайдера;
   - `LLM_BASE_URL` — полный endpoint, например `https://api.openai.com/v1/chat/completions`;
   - `LLM_MODEL` — например `gpt-4o-mini`.
5. Откройте `https://<project>.pages.dev` на iPhone и установите на экран Домой.

Без `LLM_API_KEY` используется публичный Pollinations; ответы работают, но качество/лимиты зависят от сервиса.

## Локальный запуск

```bash
cd server
PUBLIC_DIR=../public npm start
# http://127.0.0.1:8787
```

Или только статика:

```bash
python -m http.server 8898 --directory public
```

## Режимы AI

| Режим | Что происходит |
|---|---|
| `веб + AI` | `/api/assistant`, Bing RSS + GitHub + LLM |
| `веб + AI` (client) | Прямой запрос к DuckDuckGo IA + GitHub API + AI-модели |
| `веб-обзор` | Сервер не получил AI-ответ, но собрал источники |
| `локальная база` | Нет сети/сервиса — проверенный разбор ToolLens |

Внизу ответа всегда видны источники и режим.

## Структура

```
public/                     статическое PWA
  index.html
  css/ js/ data/ icons/
  screenshots/
functions/api/assistant.js  Cloudflare Pages Function
shared/assistant-core.js    поиск + синтез (Node + Workers)
server/                     Node-сервер для локального/любого хостинга
ios/                        нативная iOS-оболочка (Xcode, опционально)
.github/workflows/pages.yml деплой на GitHub Pages
wrangler.toml               Cloudflare Pages
```

## Нативная iOS-оболочка (опционально)

В `ios/` лежит SwiftUI + WKWebView проект. Нужен Mac, Xcode и подпись Apple. Инструкция: [`ios/README_IOS.md`](ios/README_IOS.md). Для большинства пользователей достаточно PWA выше.

## Приватность и ограничения

- Каталог и Legal Shield — **снимок на 2 декабря 2026**, не live-мониторинг.
- AI-запросы уходят во внешние сервисы (DuckDuckGo, GitHub, Bing, AI-провайдер). Не отправляйте чувствительные данные.
- AI может ошибаться; проверяйте источники. Legal Shield — классификатор риска, не юридическая консультация.
- Внешние ссылки открываются в браузере; приложение не запускает shell-команды.
- Каталог: 105 карточек, не финальный объём.

## Лицензия

Код — MIT. Каталог и редакционный контент — CC BY-SA 4.0; см. [`NOTICE.md`](NOTICE.md).
