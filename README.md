# Telegram-бот

**Официальный плагин [YaJarvis](https://github.com/newfpv/YaJarvis)** · Lua · v1.0.2

Пишите или присылайте голосовые сообщения своему боту — Джарвис выполнит на колонке или ответит в чате.

[![release](https://img.shields.io/github/v/release/newfpv/yajarvis-plugin-telegram?color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-telegram/releases/latest)
[![build](https://img.shields.io/github/actions/workflow/status/newfpv/yajarvis-plugin-telegram/release.yml?label=build&color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-telegram/actions)
[![license](https://img.shields.io/badge/license-MIT-23232e?color=23232e&labelColor=14141b&style=flat-square)](LICENSE)

## Что умеет

- Свой бот: токен от @BotFather — и Джарвис на связи в Telegram.
- Текстовые команды и голосовые сообщения (ГС) с выполнением действий на колонке.
- Доступ только для разрешённых Telegram ID.
- Сообщения с колонки в Telegram: «Джарвис, напиши в телеграм…».
- По желанию ответы звучат и из динамика колонки.

## Примеры

| Скажите | Что будет |
|---|---|
| Голосовое: «включи свет» | Выполнено на колонке |
| «Поставь таймер на 10 минут» | Таймер запущен |
| «Джарвис, напиши в телеграм: выхожу» | Сообщение отправлено |

## Установка

1. Откройте панель колонки с YaJarvis 0.10.26 или новее.
2. **Плагины → Каталог → Telegram-бот → Установить.**

Колонка скачает архив из [последнего релиза](https://github.com/newfpv/yajarvis-plugin-telegram/releases/latest), сверит `SHA256SUMS` и дальше будет обновлять плагин сама.

## Настройки

| Настройка | Что делает | По умолчанию |
|---|---|---|
| Bot Token от @BotFather | Создайте бота у @BotFather командой /newbot и вставьте токен сюда. Если Telegram не открывается напрямую — включите «Плагины» в Сервисы → VPN | — |
| Разрешённые Telegram ID | Числовые ID пользователей через запятую (узнать ID: напишите /start своему боту) | — |
| Озвучивать ответы вслух на колонке | Если включено, ответ на сообщение в Telegram также прозвучит из динамика колонки | выкл. |
| Пауза между опросами (сек) | Интервал опроса Telegram, от 1 до 60 секунд | 2 |

## Доступ

- Права: `tools` — инструменты для ИИ, `network` — доступ в интернет, `storage` — своё хранилище, `timers` — таймеры, `ask` — вопросы ассистенту, `transcribe` — распознавание речи.
- Сеть только к: `api.telegram.org`.

## Как устроен

```
plugin.json      манифест: id, версия, права, настройки
main.lua         код плагина (Lua 5.4)
.github/         сборка и релиз по тегу
```

## Разработка

```sh
luac -p main.lua   # проверить синтаксис (Lua 5.4)
```

**Выпуск версии.** Поднимите `version` в `plugin.json` и отправьте тег:

```sh
git tag v1.2.3 && git push origin v1.2.3
```

GitHub Actions соберёт архив и `SHA256SUMS` и опубликует релиз. Версию в каталоге обновите в
[`plugins/index.json`](https://github.com/newfpv/YaJarvis/blob/main/plugins/index.json) ядра.

Свой плагин можно начать с этого репозитория — как писать плагины, рассказано в [PLUGIN-AGENT.md](https://github.com/newfpv/YaJarvis/blob/main/docs/PLUGIN-AGENT.md).

## Лицензия

MIT
