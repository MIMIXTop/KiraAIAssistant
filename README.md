# KiraAIAssistant

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-23-00599C?logo=c%2B%2B&logoColor=white)
![aiogram](https://img.shields.io/badge/aiogram-3.x-2CA5E0?logo=telegram&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg)

**KiraAIAssistant** (также известный как **AntyCopyRight**) — интеллектуальный
Telegram-ассистент для преподавателей, который помогает управлять учебными
курсами и проверять студенческие работы на плагиат и заимствования(среди конкретной круппы студентов).

Преподаватель общается с ботом на естественном языке, а LLM-агент
самостоятельно уточняет недостающие параметры, вызывает нужные инструменты
и формирует понятный отчёт(Формирования отчетов на данный момент обдумывается алгоритм и архитектура данной функции/сервиса).

Данный проект является дипломной работай.

## Главная идея

Главной идеей данного проекта это убрать рутинную работу преподователя со студентами и добавить удобный функцианал для автоматизации базовых задач. Завернуть это все в User-friendly интерфейс, который будет выглядеть как просто общение с человеком(AI агентом) путем написания текстовых или голосовых сообщений.   

Еще можно выделить возможность работы агентра как ассистента для преподователя (принеси подай), с которым можно работать не только в личной беседе, но и в группе со студентами. 

## Экскурс 

Вообще данный проект начинался с задачи вычислить студентов которые взяли один образец документа и слегка отредактировали под свою работу(если вообще отредактировали).
Необходимо было каким-то образом сравнить работы, понять в каких местах они схожи и по итогу дать понятную статистику для преподователя кого нужно наказывать, а кого можно оставить. 
И как оказалось решение данной задачи не самое тривиальное и прям готовых решений нет. Нужно также отметить что работы сравнивать необходимо только между собой, а не с 
какой-то базой работ. После построения прототипа необходимо было придумать, как преподователь будет работать с данным сервисом и в виду повсеместного внедрения AI 
появилась идея сделать собственного AI ассистента на базе Telegram-бота.


## Архитектура

```text
                     ┌──────────────────────┐
                     │     Преподаватель    │
                     └──────────┬───────────┘
                                │ Telegram
                                ▼
                 ┌──────────────────────────────┐
                 │        telegram_agent        │
                 │  aiogram 3.x + LLM-агент     │
                 │  оркестрация через tools     │
                 └──────────────┬───────────────┘
                                │ HTTP/HTTPS
                                ▼
                 ┌──────────────────────────────┐
                 │          cpp_server          │
                 │        C++ HTTPS API         │
                 │            :8080             │
                 └───────┬──────────────┬───────┘
                         │              │ HTTP
                         │              ▼
                         │   ┌────────────────────┐
                         │   │     ml_service     │
                         │   │  FastAPI + spaCy   │
                         │   │       :8000        │
                         │   └─────────┬──────────┘
                         │             │
                         └──────┬──────┘
                                ▼
                 ┌──────────────────────────────┐
                 │  PostgreSQL (+ PgBouncer)    │
                 └──────────────────────────────┘
```

`telegram_agent` — верхнеуровневая точка входа и оркестратор. Он общается
с пользователем в Telegram, хранит контекст диалога и взаимодействует
**только с `cpp_server`**. `cpp_server` выступает единой точкой доступа
к данным и при необходимости сам обращается к `ml_service` для анализа
схожести текстов. Напрямую из `telegram_agent` в `ml_service` запросы
не отправляются. Оба сервиса работают с общей базой данных PostgreSQL.

## Компоненты

| Компонент | Назначение | Стек | Документация |
| --- | --- | --- | --- |
| [`telegram_agent`](https://github.com/MIMIXTop/AntyCopyRightAgent) | Telegram-бот и LLM-агент: диалог, tool calling, голос, документы, Google-сервисы | Python 3.13, aiogram 3.x, OpenAI SDK, Docling, pypdfium2 | [README](https://github.com/MIMIXTop/AntyCopyRightAgent/blob/master/README.md) |
| [`ml_service`](https://github.com/MIMIXTop/AntyCopyRightMLService) | Анализ текстов: сравнение разделов, лемматизация, подсветка совпадений; вызывается из `cpp_server` | Python 3.13, FastAPI, spaCy, PostgreSQL | [README](https://github.com/MIMIXTop/AntyCopyRightMLService/blob/main/README.md) |
| [`cpp_server`](https://github.com/MIMIXTop/AntyCopyRightCppServer) | HTTPS-сервер: курсы, студенты, задания, авторизация и хранение данных | C++23, Boost.Beast/Asio, OpenSSL, libpqxx, CMake | [README](https://github.com/MIMIXTop/AntyCopyRightCppServer/blob/main/README.md) |

## Возможности

- **Диалог с агентом** — понимание запросов на естественном языке,
  интерактивное уточнение параметров и вызов инструментов (Function Calling).
- **Работа с курсами** — курсы, задания, анонсы, материалы, разделы,
  студенты и академические группы.
- **Интеграции** — Google Drive, Google Sheets и Google Forms.
- **Проверка на плагиат** — запуск анализа схожести работ и отслеживание
  статуса проверки.
- **Голосовые функции** — распознавание речи (Speech-to-Text) и озвучка
  ответов (Text-to-Speech).
- **Документы** — чтение PDF и PPTX, включая сканы с OCR.
- **Веб-поиск** — поиск статей, ссылок и изображений.
- **Групповые чаты** — работа по упоминанию или команде с ограниченным
  набором инструментов и отдельным контекстом для каждого участника.

## Технологический стек

| Слой | Технологии |
| --- | --- |
| Telegram-агент | Python 3.13, uv, aiogram 3.x, OpenAI SDK, pypdfium2, Docling, ffmpeg |
| ML-сервис | Python 3.13, uv, FastAPI, spaCy, pybind11, PostgreSQL |
| C++-сервер | C++23, CMake 3.20+, Boost.Beast/Asio, OpenSSL, libpqxx, ICU, Poppler |
| Инфраструктура | Docker, Docker Compose, PostgreSQL 18, PgBouncer |

## Быстрый старт

Клонируйте репозиторий вместе с сабмодулями:

```bash
git clone --recurse-submodules https://github.com/MIMIXTop/KiraAIAssistant.git
cd KiraAIAssistant
```

1. Поднимите PostgreSQL и примените схему из `cpp_server/sql/create.sql`
   (для локального запуска есть `cpp_server/docker-compose.yml`).
2. Установите зависимости Python-сервисов через `uv sync` в `telegram_agent`
   и `ml_service`; соберите `cpp_server` с помощью CMake.
3. Создайте `.env` в каталогах сервисов — примеры переменных приведены
   в README соответствующих компонентов.
4. Запустите `ml_service`, `cpp_server` и `telegram_agent`.

Подробные инструкции по настройке и запуску смотрите в README компонентов:

- [telegram_agent](https://github.com/MIMIXTop/AntyCopyRightAgent/blob/master/README.md)
- [ml_service](https://github.com/MIMIXTop/AntyCopyRightMLService/blob/main/README.md)
- [cpp_server](https://github.com/MIMIXTop/AntyCopyRightCppServer/blob/main/README.md)

## Структура репозитория

```text
KiraAIAssistant/
├── telegram_agent/   # Telegram-бот и LLM-агент (git-сабмодуль)
├── ml_service/       # ML-сервис анализа текстов (git-сабмодуль)
├── cpp_server/       # C++ HTTPS-сервер (git-сабмодуль)
├── .gitmodules       # Описание сабмодулей
├── LICENSE           # Лицензия MIT
└── README.md         # Этот файл
```

Каждый компонент является отдельным репозиторием и подключается как
git-сабмодуль.


## Лицензия

Проект распространяется под лицензией **MIT**. Подробности — в файле
[LICENSE](LICENSE).
