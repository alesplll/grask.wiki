# Детали сервисов

## 1. [AuthZ Engine (Леша)](Services-%E2%80%94-AuthZ)
Единственный сервис авторизации в open-S3. Отвечает на вопрос: **«может ли `subject` выполнить `action` над `object`?»** — и возвращает ALLOW / DENY.

Решение принимается путём обхода графа отношений в Neo4j: пользователь → (транзитивно через группы) → ресурс.


## 2. [Data Node](Services-%E2%80%94-Data-Node)

## 3. [Gateway](Services-%E2%80%94-Gateway)

## 4. [Metadata](Services-%E2%80%94-Metadata)



