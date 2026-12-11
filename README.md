# Desa Harmonis 2 · рекламный дашборд v3 (вид финансового дашборда)

Сайт: https://igoradakhovskiy-cyber.github.io/desa-dashboard-v3/

Копия `desa-dashboard-v2` в оформлении личного финансового дашборда: боковая панель
с разделами и списком потоков (EN / DE / RU), липкая верхняя строка с переключателем
потока, белые карточки с тонкой рамкой, шрифт Inter, плитки показателей с мини-графиками,
шестиугольные диаграммы долей. На телефоне разделы — полоса вкладок сверху.
Данные, срезы и логика те же, что в v2: пайплайн и расчёты скопированы без изменений,
поменялось только оформление.

## Как обновляются данные

GitHub Actions (`.github/workflows/deploy.yml`) раз в 3 часа, при каждом пуше в `main`
и по кнопке «Run workflow»:

1. `scripts/fetch-meta.mjs` забирает статистику кабинета и постеры креативов из Meta API;
2. `scripts/fetch-crm.mjs` подтягивает выгрузку CRM из Google-таблицы;
3. `scripts/encrypt-data.mjs` шифрует данные паролем дашборда (AES-256-GCM);
4. Vite собирает страницу, она уезжает на GitHub Pages.

На сайте лежит только зашифрованный файл: без пароля цифры не прочитать.

Секреты и переменные репозитория:

| имя | тип | что это |
|---|---|---|
| `DASHBOARD_PASSWORD` | secret | пароль для входа на дашборд |
| `META_ACCESS_TOKEN` | secret | системный токен Meta |
| `META_ACCOUNT_ID` | variable | рекламный кабинет |
| `SHEET_ID` | variable | Google-таблица с выгрузкой CRM |

Сменить пароль: `gh secret set DASHBOARD_PASSWORD --repo igoradakhovskiy-cyber/desa-dashboard-v3`,
затем `gh workflow run deploy.yml --repo igoradakhovskiy-cyber/desa-dashboard-v3`.

## Локально

```bash
npm ci
# открытые данные: путь к latest.json, собранному пайплайном (в эту папку его не кладём)
LOCAL_DATA=/путь/к/latest.json npm run dev   # http://localhost:5173/desa-dashboard-v3/?local — без пароля
```

`?local` работает только в режиме разработки: в сборку для сайта он не попадает.

Как развернуть такой же дашборд на другой проект: `docs/REPLICATE.md`.
