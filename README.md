# Eternity

Сайт Minecraft-сервера **Eternity** — чемпионат в стиле MCC: командные игры, очки и ELO-рейтинг.

- **IP:** `eternity.joinmc.cloud`
- **Discord:** https://discord.gg/5ykMa3s5Dk

## Структура

| Файл | Назначение |
|------|-----------|
| `index.html` | Главная: герой, скриншоты, топ-5, CTA |
| `players.html` | Статистика игроков (поиск, сортировка, профили) |
| `site.css` | Фирменный стиль (чёрный + золото) |
| `players.json` | Данные статистики, выгружает плагин Championship (`/ch export`) |
| `img/` | Скриншоты арены и лобби |

## Локальный запуск

Любой статический сервер, например:

```powershell
npx serve .
```

## Публикация статистики

Плагин Championship умеет сам обновлять `players.json` в корне репозитория через GitHub API
(настройки `site.repo`, `site.token`, `site.publish` в `config.yml`).
