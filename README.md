# Александр Черемисов

Junior QA. Пишу тесты на pytest и Playwright, проверяю API в Postman, разбираю запросы в DevTools, оформляю дефекты в YouTrack. Ищу работу или стажировку — удалённо или с переездом.

## Проекты

- **[api-testing](https://github.com/AllChe10/api-testing)** — клиент REST API и тесты к нему: 7 unit + 3 integration, покрытие `api_client.py` 100%, коллекция Postman на 3 запроса и 7 проверок. В GitHub Actions три job: unit-тесты с покрытием, прогон коллекции и integration-тесты.
- **[python-order-manager](https://github.com/AllChe10/python-order-manager)** — консольный менеджер заказов: ООП, JSON, 60 тестов, CI.
- **[order_api](https://github.com/AllChe10/order_api)** — сервис заказов на FastAPI и PostgreSQL: `GET /orders/{id}`, `POST /orders` с Pydantic-валидацией, пул соединений psycopg 3, 6 тестов pytest. Тесты работают с отдельной базой, созданные заказы удаляются фикстурой.
- **[website_parser](https://github.com/AllChe10/website_parser)** — парсер каталога Books to Scrape и UI-тесты Playwright: requests, BeautifulSoup, CSV, 23 теста парсера и 7 UI-тестов. В GitHub Actions две job; при падении UI-тестов trace и скриншот сохраняются артефактом. Ручные проверки — чек-лист и два баг-репорта.

## Навыки

Python · pytest · FastAPI · Pydantic · psycopg 3 · SQL (PostgreSQL, SQLite) · Playwright · requests · BeautifulSoup · Postman · DevTools · Git · GitHub Actions · YouTrack

## Что проверял

- API: статусы, тело ответа, ошибки, таймауты; unit-тесты с моками и integration.
- FastAPI и PostgreSQL: `GET /orders/{id}` и `POST /orders`, коды `201`, `404` и `422`, отдельная тестовая база и удаление созданных записей фикстурой.
- Веб: Network и Console, коды и заголовки, Mixed Content; формы, GET и POST.
- UI: 7 тестов Playwright на каталог Books to Scrape — заголовки, переходы, карточка товара, пагинация; Page Object.
- Дефекты: [BUG-001](https://github.com/AllChe10/website_parser/blob/main/bugs/BUG-001-mixed-content-jquery.md) и [BUG-002](https://github.com/AllChe10/website_parser/blob/main/bugs/BUG-002-add-to-basket-button.md), заведены в YouTrack как [BTS-3](https://allche.youtrack.cloud/issue/BTS-3) и [BTS-2](https://allche.youtrack.cloud/issue/BTS-2).
- CI: pytest, Postman-коллекция и UI-тесты Playwright в GitHub Actions; отчёт и артефакты упавших тестов.

## Контакты

- GitHub: [@AllChe10](https://github.com/AllChe10)
- Telegram: [@Alexchere](https://t.me/Alexchere)
- Email: sasha.cheremisov79@gmail.com
