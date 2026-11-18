# API бэкенда

Все ручки под префиксом `/api`. Интерактивная документация (Swagger) — `http://localhost:8000/docs`.

| Ручка | Что отдаёт | Кэш |
|---|---|---|
| `GET /api/users/{login}` | профиль (`/users/{login}`) | да |
| `GET /api/users/{login}/repos` | до 100 репозиториев | да |
| `GET /api/rate_limit` | лимит GitHub API | нет |
| `GET /api/health` | статус, включён ли OAuth, TTL кэша, последний гостевой лимит | — |
| `GET /api/auth/login?next=/path` | редирект на GitHub для входа | — |
| `GET /api/auth/callback` | завершение входа, ставит cookie сессии | — |
| `POST /api/auth/logout` | выход | — |
| `GET /api/auth/me` | `{enabled, user: {login, avatar_url} \| null}` | — |

`login` проверяется по правилам GitHub: латиница, цифры и дефис, до 39 символов.

Каждый ответ содержит заголовки `x-ratelimit-limit`, `x-ratelimit-remaining`, `x-ratelimit-reset` — последний известный лимит текущего пользователя или гостей.

### Ошибки
| Код | `detail` | Когда |
|---|---|---|
| 401 | `unauthorized` | пользователь отозвал доступ, сессия сбрасывается |
| 404 | `not_found` | пользователь GitHub не найден |
| 422 | — | некорректный логин |
| 429 | `rate_limit` | лимит исчерпан; `reset` — unix-время сброса, для гостей `login_available` |
| 502 | — | GitHub недоступен или ответил ошибкой |
