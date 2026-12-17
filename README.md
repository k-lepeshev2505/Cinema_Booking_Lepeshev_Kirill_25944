# Cinema Booking

Курсовой проект по дисциплине «Основы объектно-ориентированного программирования».

Cinema Booking — настольное приложение для автоматизации работы сотрудника небольшого кинотеатра. Позволяет управлять расписанием сеансов, просматривать занятость мест и выполнять операции с билетами.

## Возможности

- Управление залами и расписанием сеансов.
- Просмотр схемы зала и занятости мест на выбранном сеансе.
- Поиск и фильтрация сеансов.
- Бронирование, выкуп и отмена билетов.
- Поиск билетов по номеру и просмотр билетов сеанса с фильтрацией по статусу.

Отменённые билеты сохраняются в истории, а освободившиеся места можно бронировать повторно. Система предотвращает пересечение сеансов в одном зале и повторное бронирование занятого места.

## Технологии

- C++17
- Qt Widgets 6
- PostgreSQL 18
- CMake
- libpq
- GoogleTest

## Сборка и запуск

Проект проверен в Windows с Qt 6.12.1, MinGW GCC 15.1.0, CMake 3.30.5 и PostgreSQL 18.6.

Для сборки через Qt Creator необходимы комплект Qt MinGW 64-bit, CMake и PostgreSQL с библиотекой libpq.

1. Создайте базу данных `cinema_booking` и выполните в ней скрипт [sql/schema.sql](sql/schema.sql).
2. Создайте пользователя PostgreSQL `cinema_app` с паролем. В базе `cinema_booking` выдайте ему права на подключение и работу с таблицами:

   ```sql
   GRANT CONNECT ON DATABASE cinema_booking TO cinema_app;
   GRANT USAGE ON SCHEMA public TO cinema_app;
   GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE
       public.halls, public.sessions, public.tickets TO cinema_app;
   GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO cinema_app;
   ```

3. Если сервер требует пароль, добавьте его в локальный файл `%APPDATA%\postgresql\pgpass.conf`:

   ```text
   127.0.0.1:5432:cinema_booking:cinema_app:ваш_пароль
   ```

   Не добавляйте файл с паролем в репозиторий.

4. Откройте корневой `CMakeLists.txt` в Qt Creator и выберите комплект Desktop Qt MinGW 64-bit. Укажите пути к библиотеке и заголовкам PostgreSQL в настройках CMake.
5. Соберите проект и запустите цель `cinema_app`. В Windows при сборке с Qt 6 и MinGW необходимые библиотеки копируются в каталог сборки. Из этого каталога приложение можно запустить через `cinema_app.exe` без Qt Creator.

По умолчанию приложение подключается к локальному серверу PostgreSQL со следующими параметрами:

```text
host=127.0.0.1 port=5432 dbname=cinema_booking user=cinema_app connect_timeout=5
```

Для подключения с другими параметрами задайте переменную `CINEMA_DB_CONNINFO`. При запуске через Qt Creator укажите её в настройках среды запуска цели `cinema_app`. При запуске через `cinema_app.exe` задайте её в среде Windows. Пароль храните в `pgpass.conf`.

При первой настройке CMake загружает GoogleTest из GitHub.

## Тестирование

Проект содержит 89 модульных тестов и один интеграционный сценарий.

Команды выполняются из корневого каталога проекта. Вместо `build-qt` укажите каталог сборки, выбранный при настройке проекта в Qt Creator.

Для запуска модульных тестов:

```powershell
ctest --test-dir build-qt --output-on-failure -LE integration
```

Для запуска всех тестов, включая интеграционный сценарий, установите `ENABLE_INTEGRATION_TESTS=ON` в настройках CMake, повторно настройте и соберите проект.

Задайте переменную `CINEMA_TEST_DB_CONNINFO` для подключения к отдельной тестовой базе. При запуске из PowerShell выполните следующие команды:

```powershell
$env:CINEMA_TEST_DB_CONNINFO = "host=127.0.0.1 port=5432 dbname=cinema_booking_test user=postgres connect_timeout=5"

ctest --test-dir build-qt --output-on-failure
```

При запуске через Qt Creator выберите конфигурацию `cinema_storage_checks` и добавьте `CINEMA_TEST_DB_CONNINFO` в среду запуска. Указанный пользователь должен иметь доступ к служебной базе `postgres` и право пересоздавать таблицы в тестовой базе. Если тестовой базы ещё нет, для её автоматического создания потребуется право `CREATEDB`. При парольной аутентификации добавьте отдельные записи для `postgres` и `cinema_booking_test` в `pgpass.conf`.

**Внимание:** интеграционный сценарий пересоздаёт таблицы в `cinema_booking_test` и удаляет предыдущие данные. Эта база предназначена исключительно для тестирования. Переменная `CINEMA_DB_CONNINFO` для интеграционных тестов не используется.

## Покрытие кода

Инструкция по измерению покрытия приведена в [docs/coverage.md](docs/coverage.md).

Измерение охватывает ядро приложения и слой взаимодействия с PostgreSQL (`src/cinema` и `src/storage`). Код графического интерфейса Qt в расчёт не включён.

Сохранённые результаты доступны в [HTML-отчёте](docs/coverage-results/index.html).

## Документация

Работа с приложением, его устройство и ограничения описаны в
[документации](docs/documentation.md).

## Структура проекта

```text
cinema-booking/
│
├── src/
│   ├── main.cpp
│   ├── cinema/             # Модели и прикладная логика
│   ├── storage/            # Работа с PostgreSQL
│   └── gui/                # Окна, формы и ресурсы Qt
│
├── sql/
│   └── schema.sql          # Схема базы данных
│
├── tests/                  # Модульные и интеграционные тесты
│
├── docs/
│   ├── documentation.md    # Руководство и устройство приложения
│   ├── coverage.md         # Инструкция по измерению покрытия
│   └── coverage-results/   # Сохранённые отчёты gcovr
│
├── CMakeLists.txt          # Конфигурация сборки
└── README.md
```