# Гномир. Серце Гори

Браузерна idle-клікер гра: гном Гномир копає вглиб гори, щоб зібрати уламки Серця Гори.
Заробляє на rewarded-рекламі порталів (Poki, CrazyGames).

- Грати: відкрий `index.html` у браузері (без збірки, один файл).
- [Аналітика ринку](docs/01-analytics.md)
- [Історія](docs/02-story.md)
- [Технічне завдання](docs/03-tz.md)

## Як підключити рекламу порталу

Гра сама визначає SDK. Додай у `<head>` скрипт SDK порталу:

- Poki: `<script src="https://game-cdn.poki.com/scripts/v2/poki-sdk.js"></script>`
- CrazyGames: `<script src="https://sdk.crazygames.com/crazygames-sdk-v3.js"></script>`

Без SDK працює демо-режим (3-секундна заглушка замість реклами).
Перед подачею звір виклики з актуальною документацією SDK.
