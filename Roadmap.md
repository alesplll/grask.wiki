# Дорожная карта Grask

Состояние на 25 декабря 2026 года по [этапам](https://github.com/alesplll/grask/milestones) и [задачам GitHub](https://github.com/alesplll/grask/issues).

## Первый этап завершён

В Compose проверены запуск и миграции. Gateway принимает подписанные запросы к объектам. Auth подтверждает UUID пользователя для временных ключей. AuthZ проверяет чтение и поддерживает выдачу и отзыв прямого права. Проверки CI учитывают изменённые файлы в PR. После слияния кода в main запускается полный набор. Правки только документации обходятся без сборки сервисов. [Состав проверок](https://github.com/alesplll/grask/blob/main/docs/ci.md).

## Второй этап — работа двух пользователей

| Задача | Что добавляем |
|---|---|
| [#55](https://github.com/alesplll/grask/issues/55) | CreateBucket, HeadBucket, ListBuckets и DeleteBucket проверены с boto3 |
| [#78](https://github.com/alesplll/grask/issues/78) | Выдача и отзыв READ по UUID объекта проверены с двумя аккаунтами |
| [#79](https://github.com/alesplll/grask/issues/79) | ListObjectsV2 для владельца бакета реализован и проверен с boto3 |
| [#52](https://github.com/alesplll/grask/issues/52) | Проверки прав записи и резервирование квоты при PUT |
| [#53](https://github.com/alesplll/grask/issues/53) | Расширение GET и HEAD, Range и условные запросы |
| [#54](https://github.com/alesplll/grask/issues/54) | Сквозная проверка пользовательского сценария и отказов |

## До первого релиза

После демонстрации предстоит проверить повторные запросы, восстановление после сбоев, сверку расхода квот и очистку данных. Для закрытой альфы нужны изоляция сервисов, мониторинг, проверенное восстановление из резервной копии и запуск на чистой машине. [Критерии приёмки v0.1](https://github.com/alesplll/grask/issues/84).

Отдельные направления — [веб-консоль](https://github.com/alesplll/grask/issues/89), [multipart через Gateway](https://github.com/alesplll/grask/issues/58), [подписанные ссылки](https://github.com/alesplll/grask/issues/60) и [нагрузочные испытания](https://github.com/alesplll/grask/issues/63).
