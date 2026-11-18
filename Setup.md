# Установка и запуск

### Требования
- Node.js 18+ и npm
- Python 3.13 и [uv](https://docs.astral.sh/uv/)

### Локальный запуск
```bash
npm install
cp server/.env.example server/.env   # вписать GITHUB_CLIENT_ID/SECRET и SESSION_SECRET
npm run server                        # бэкенд: http://localhost:8000, документация — /docs
npm run dev                           # фронт: http://localhost:5173, /api проксируется на :8000
```

Без `GITHUB_CLIENT_ID/SECRET` приложение тоже работает — просто без кнопки входа, все пользователи в гостевом режиме.

### Настройка OAuth
1. Создать OAuth App: <https://github.com/settings/developers> → **New OAuth App**
   - Homepage URL — `http://localhost:5173`
   - Authorization callback URL — `http://localhost:5173/api/auth/callback`
2. Заполнить `server/.env`:

| Переменная | Назначение |
|---|---|
| `GITHUB_CLIENT_ID` | публичный идентификатор OAuth App |
| `GITHUB_CLIENT_SECRET` | секрет приложения, только на бэке, в git не коммитить |
| `SESSION_SECRET` | ключ шифрования cookie сессии, длинная случайная строка; без него сессии сбрасываются при перезапуске |
| `SESSION_TTL` | срок жизни сессии в секундах (по умолчанию 30 дней) |
| `COOKIE_SECURE` | `true` в проде за HTTPS |
| `CACHE_TTL` | время жизни кэша в секундах (по умолчанию 3600) |

### Скрипты
| Команда | Что делает |
|---|---|
| `npm run dev` | dev-сервер Vite |
| `npm run server` | бэкенд через `uv run uvicorn --reload` |
| `npm run build` | production-сборка фронта в `dist/` |
| `npm run preview` | просмотр собранного фронта |
| `npm run lint` | ESLint |

### Продакшен
- Отдельное OAuth App с callback `https://<домен>/api/auth/callback` (у OAuth App один callback URL, поэтому dev и прод — разные приложения).
- Фронт и `/api` — на одном домене через reverse proxy, иначе cookie сессии не дойдёт.
- Секреты — в переменных окружения хостинга, `COOKIE_SECURE=true`, только HTTPS.
- `SESSION_SECRET` постоянный и одинаковый на всех инстансах. Смена секрета разлогинивает всех.
