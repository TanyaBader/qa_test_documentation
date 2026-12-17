# Тестовая документация QA

🌐 [Read in English](README.md)

Практические шаблоны тестовой документации и живой разбор реального стенда: чит-листы по видам тестирования, тест-кейсы для функциональных, API-, security-, мобильных и нагрузочных проверок, шаблоны баг-репортов и практическая проверка магазина Swag Labs (`saucedemo.com`).

## Шаблоны и структура репозитория

| Файл (RU) | Файл (EN) | Что внутри |
| :--- | :--- | :--- |
| [`testing_cheat_sheets.ru.md`](testing_cheat_sheets.ru.md) | [`testing_cheat_sheets.md`](testing_cheat_sheets.md) | Быстрые идеи проверок для функционального, security, UI/UX, API, нагрузочного, локализационного, smoke, регрессионного, мобильного и кроссбраузерного тестирования |
| [`test_cases.ru.md`](test_cases.ru.md) | [`test_cases.md`](test_cases.md) | Примеры тест-кейсов: граничные значения, авторизация/IDOR, идемпотентность API, мобильные прерывания и метрики производительности |
| [`bug_reports.ru.md`](bug_reports.ru.md) | [`bug_reports.md`](bug_reports.md) | Шаблоны баг-репортов для UI/функциональных багов, API/бэкенда (`cURL` и `trace_id`), мобильных крашей и регрессий на проде |
| [`devtools_charles_scenarios.ru.md`](devtools_charles_scenarios.ru.md) | [`devtools_charles_scenarios.md`](devtools_charles_scenarios.md) | Практические QA-сценарии для анализа HTTP-трафика, заголовков, ошибок API/Console и негативных проверок в DevTools и Charles Proxy |

## Практический кейс: Swag Labs (`saucedemo.com`)

Комплект артефактов в папке [`case_study_saucedemo/`](case_study_saucedemo/) с проверкой ключевых сценариев покупки, негативных случаев, валидации и трех разноплановых дефектов:

| Артефакт | RU | EN | Описание |
| :--- | :---: | :---: | :--- |
| **Чек-лист** | [`checklist.ru.md`](case_study_saucedemo/checklist.ru.md) | [`checklist.md`](case_study_saucedemo/checklist.md) | 16 проверок (`13 Pass / 3 Fail`) со ссылками на найденные баги |
| **Тест-кейсы** | [`test_cases.ru.md`](case_study_saucedemo/test_cases.ru.md) | [`test_cases.md`](case_study_saucedemo/test_cases.md) | 5 детальных кейсов: покупка E2E, `locked_out_user`, валидация, налог, защита роута |
| **Баг `ABOUT-403`** | [`bug_about_403.ru.md`](case_study_saucedemo/bug_about_403.ru.md) | [`bug_about_403.md`](case_study_saucedemo/bug_about_403.md) | Ошибка `403 Forbidden` при переходе в **About** под `problem_user` |
| **Баг `CART-ADD-ERR`** | [`bug_cart_add_err.ru.md`](case_study_saucedemo/bug_cart_add_err.ru.md) | [`bug_cart_add_err.md`](case_study_saucedemo/bug_cart_add_err.md) | Необработанное исключение `Uncaught Error: Failed to add item to the cart` в консоли |
| **Баг `CHK-LASTNAME`** | [`bug_chk_lastname.ru.md`](case_study_saucedemo/bug_chk_lastname.ru.md) | [`bug_chk_lastname.md`](case_study_saucedemo/bug_chk_lastname.md) | Ввод в **Last Name** перезаписывает **First Name** и блокирует чекаут |

## Практический кейс: тестирование трафика в Charles Proxy (`shop.tastycoffee.ru`)

Практический кейс перехвата и модификации HTTP/HTTPS-трафика в папке [`case_study_charles_tastycoffee/`](case_study_charles_tastycoffee/) ([RU](case_study_charles_tastycoffee/README.ru.md) / [EN](case_study_charles_tastycoffee/README.md)) с таблицей-шпаргалкой по функциям **Charles Proxy** и видеозаписями проверок:

| Сценарий / Артефакт | Инструмент Charles | Что проверялось |
| :--- | :--- | :--- |
| **Шпаргалка по функциям** | Фильтрация, логи `.chls`, SSL Proxying, Map Local/Remote, Breakpoints, Rewrite, Throttling | Справочная таблица по основным возможностям сниффера и их применению в QA |
| **Подмена названия товара** | **Breakpoints** | Перехват и редактирование ответа «на лету»: замена названия кофе (*«Руанда Кигали»* → *«КофеКофеКофеКофеКофе»*) |
| **Замена изображения** | **Map Local** | Подмена ответа сервера локальным файлом с диска вместо оригинальной картинки товара |
| **Изменение цены по правилу** | **Rewrite** | Автоматическая замена стоимости кофе (`649` руб. → `1` руб.) в теле ответа сервера |
| **Медленное соединение** | **Throttling** | Эмуляция скорости `56 kbps Modem` для проверки времени загрузки страницы и отображения картинок |

## Практический кейс: анализ логов и падения мобильного приложения (`Android Logcat`)

Практический разбор падения мобильного приложения онлайн-банка в папке [`case_study_mobile_logs/`](case_study_mobile_logs/) ([RU](case_study_mobile_logs/README.ru.md) / [EN](case_study_mobile_logs/README.md)): уровни логирования, фильтры Logcat, разбор стектрейса (`NullPointerException`) и оформленный баг-репорт `BUG-101`.

## Практический кейс: разбор ошибки API `502 Bad Gateway` и сетевых логов

Практический разбор ошибки оформления заказа в папке [`case_study_api_502_checkout/`](case_study_api_502_checkout/) ([RU](case_study_api_502_checkout/README.ru.md) / [EN](case_study_api_502_checkout/README.md)): анализ заголовков, `X-Request-Id`, ответа `UPSTREAM_TIMEOUT`, воспроизведение через `cURL` и баг-репорт `BUG-102`.

## Как пользоваться документацией
- **Берите чит-лист** перед исследовательским тестированием, регрессом или проверкой новой фичи, чтобы быстро накидать идеи проверок по рискам.
- **Смотрите кейс по SauceDemo как пример связки** - как чек-лист, тест-кейсы и баг-репорты дополняют друг друга на одном объекте.
- **Фиксируйте факты в баг-репортах** - отделяйте фактическое поведение от гипотез о причине и не оставляйте в примерах реальные токены и секреты.
