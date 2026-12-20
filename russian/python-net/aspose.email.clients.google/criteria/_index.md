---
title: "Criteria"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 100
url: /ru/python-net/aspose.email.clients.google/criteria/
---

## Criteria class

Критерии соответствия сообщения.

Тип Criteria раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| Criteria() | Инициализирует новый экземпляр класса Criteria |
## Свойства
| Имя | Описание |
| :- | :- |
| from_address | Отображаемое имя или адрес электронной почты отправителя. |
| to | Отображаемое имя или адрес электронной почты получателя. Включает получателей в полях заголовков "to", "cc" и "bcc". <br/>            Вы можете использовать только локальную часть адреса электронной почты.<br/>            Например, "example" и "example@" оба соответствуют "example@gmail.com". Это поле не чувствительно к регистру. |
| тема | Фраза без учёта регистра, найденная в теме сообщения. Пробелы в начале и в конце обрезаются, а соседние пробелы сворачиваются. |
| query | Возвращать только сообщения, соответствующие указанному запросу. Поддерживает тот же формат запросов, что и поле поиска Gmail.<br/>            Например, "from:someuser@example.com rfc822msgid:somemsgid@example.com is:unread". |
| negated_query | Возвращать только сообщения, не соответствующие указанному запросу. Поддерживает тот же формат запросов, что и поле поиска Gmail. <br/>            Например, "from:someuser@example.com rfc822msgid:somemsgid@example.com is:unread". |
| has_attachment | Есть ли у сообщения вложения. |
| exclude_chats | Следует ли исключать чаты из ответа. |
| размер | Размер всего сообщения RFC822 в байтах, включая все заголовки и вложения. |
| size_comparison | Как размер сообщения в байтах должен соотноситься с полем size. |

### См. также

* namespace [aspose.email.clients.google](/email/python-net/aspose.email.clients.google/)
* assembly [Aspose.Email](/email/python-net/)

