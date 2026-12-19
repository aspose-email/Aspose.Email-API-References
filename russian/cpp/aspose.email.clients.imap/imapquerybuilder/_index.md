---
title: "Aspose::Email::Clients::Imap::ImapQueryBuilder класс"
linktitle: "ImapQueryBuilder"
articleTitle: "ImapQueryBuilder"
second_title: "Aspose.Email for C++"
description: "Представляет построитель поискового выражения, используемого протоколом IMAP."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.imap/imapquerybuilder/
---

## ImapQueryBuilder class

**Inherits:** Aspose::Email::Tools::Search::MailQueryBuilder

Представляет построитель поискового выражения, используемого протоколом IMAP.

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ImapQueryBuilder (2 overloads)](./imapquerybuilder/) | Инициализирует новый экземпляр класса ImapQueryBuilder. |

## Методы

| Имя | Описание |
| --- | --- |
| [CustomSearch](./customsearch/) | Ищет сообщения согласно расширенному синтаксису поиска сервера. |
| [get_ESearchParameters](./get_esearchparameters/) | Получает параметры ESEARCH. Этот метод работает только если сервер поддерживает расширение ESEARCH. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315 |
| [get_MessageSize](./get_messagesize/) | Получает сообщения указанного размера. |
| [get_ModSeq](./get_modseq/) | Последовательность модификаций |
| [get_UniqueId](./get_uniqueid/) | Уникальный идентификатор |
| [HasFlags](./hasflags/) | Искать сообщения с указанными флагами. |
| [HasHeader](./hasheader/) | Ищет сообщения, у которых есть заголовок с указанным именем поля и содержащий указанную строку в тексте заголовка (то, что следует после двоеточия). Если строка для поиска имеет нулевую длину, это соответствует всем сообщениям, у которых есть строка заголовка с указанным именем поля, независимо от содержимого. |
| [HasNoFlags](./hasnoflags/) | Искать сообщения с неуказанными флагами. |
| [set_ESearchParameters](./set_esearchparameters/) | Устанавливает параметры ESEARCH. Этот метод работает только если сервер поддерживает расширение ESEARCH. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315 |

