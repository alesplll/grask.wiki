# Детали сервисов

## 1. [AuthZ Engine (Леша)](https://github.com/alesplll/opens3-rebac/wiki/Services-%E2%80%94-AuthZ)
Единственный сервис авторизации в open-S3. Отвечает на вопрос: **«может ли `subject` выполнить `action` над `object`?»** — и возвращает ALLOW / DENY.

Решение принимается путём обхода графа отношений в Neo4j: пользователь → (транзитивно через группы) → ресурс.


## 2. [Data Node](https://github.com/alesplll/opens3-rebac/wiki/Services-%E2%80%94-Data-Node)

## 3. [Gateway](https://github.com/alesplll/opens3-rebac/wiki/Services-%E2%80%94-Gateway)

## 4. [Metadata](https://github.com/alesplll/opens3-rebac/wiki/Services-%E2%80%94-Metadata)



