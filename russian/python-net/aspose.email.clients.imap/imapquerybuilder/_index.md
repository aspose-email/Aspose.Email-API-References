---
title: "ImapQueryBuilder"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 260
url: /ru/python-net/aspose.email.clients.imap/imapquerybuilder/
---

## ImapQueryBuilder class

Представляет построитель поискового выражения<br/>            которое используется протоколом IMAP.

Тип ImapQueryBuilder раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| ImapQueryBuilder(default_encoding) | Инициализирует новый экземпляр класса ImapQueryBuilder |
| ImapQueryBuilder() | Инициализирует новый экземпляр класса [ImapQueryBuilder](/email/python-net/aspose.email.clients.imap/imapquerybuilder/). |
## Свойства
| Имя | Описание |
| :- | :- |
| to | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле TO структуры конверта. |
| text | Получает поле, позволяющее находить сообщения, содержащие указанную строку в заголовках (subject, from, to, cc) и теле сообщения. |
| bcc | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле BCC структуры конверта. |
| body | Получает поле, позволяющее находить сообщения, содержащие указанную строку в теле сообщения. |
| cc | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле CC структуры конверта. |
| from_address | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле FROM структуры конверта. |
| тема | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле SUBJECT структуры конверта. |
| default_encoding | Получает кодировку по умолчанию (charset) для построителя запросов. |
| internal_date | Получает поле, позволяющее находить сообщения по внутренней дате. |
| sent_date | Получает поле, позволяющее находить сообщения по дате отправки. |
| message_size | Получает сообщения указанного размера. |
| unique_id | Уникальный идентификатор |
| e_search_parameters | Получает или задает параметры ESEARCH<br/>            Этот метод работает только если сервер поддерживает расширение ESEARCH. <br/>            Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| mod_seq | Последовательность модификаций |
## Методы
| Имя | Описание |
| :- | :- |
| either(query1, query2) |  |
| get_query() |  |
| has_flags(flags) |  |
| has_no_flags(flags) |  |
| has_header(field_name, field_value) |  |
| custom_search(field_value) |  |

### См. также

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

