# OpenS3-ReBAC Wiki

Актуализировано: 2026-09-11.

OpenS3-ReBAC — учебный монорепозиторий внутренних сервисов объектного хранилища с
ReBAC-авторизацией. Сейчас реализованы Auth, Users, AuthZ, Metadata, Storage и
Quota. Внешний Gateway отсутствует, поэтому checkout пока не предоставляет готовый
S3 HTTP endpoint для стандартных SDK.

Документы Wiki различают текущий runtime и проект. Репликация, placement,
versioning lifecycle, Gateway orchestration и часть Kafka cleanup остаются целью,
пока соответствующий end-to-end runtime не реализован и не проверен.

## Навигация

- [[Architecture]] — текущие границы и целевой поток;
- [[Services]] — сервисы и зависимости;
- [[Architecture-‐-Sequence-Diagrams]] — нормативные последовательности;
- [[Основная-проблема-доставки-и-варианты-ее-решения]] — граница DB/Kafka;
- [[Glossary]] — используемые термины;
- [[Roadmap]] — реализовано и остаётся сделать;
- [[Team]] — роли, требующие подтверждения владельцами.

Основная документация запуска находится в
[README](https://github.com/alesplll/opens3-rebac/blob/main/README.md) и
[GETTING_STARTED](https://github.com/alesplll/opens3-rebac/blob/main/GETTING_STARTED.md).
