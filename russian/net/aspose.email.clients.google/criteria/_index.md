---
title: "Класс Criteria"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Google.Criteria класс. Критерии соответствия сообщения"
type: docs
weight: 14300
url: /ru/net/aspose.email.clients.google/criteria/
---
## Criteria class

Критерии соответствия сообщения.

```csharp
public class Criteria
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Criteria](criteria/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [ExcludeChats](../../aspose.email.clients.google/criteria/excludechats/) { get; set; } | Определяет, следует ли исключать чаты в ответе. |
| [From](../../aspose.email.clients.google/criteria/from/) { get; set; } | Отображаемое имя отправителя или адрес электронной почты. |
| [HasAttachment](../../aspose.email.clients.google/criteria/hasattachment/) { get; set; } | Определяет, содержит ли сообщение вложения. |
| [NegatedQuery](../../aspose.email.clients.google/criteria/negatedquery/) { get; set; } | Возвращать только сообщения, не соответствующие указанному запросу. Поддерживает тот же формат запросов, что и поле поиска Gmail. Например, "from:someuser@example.com rfc822msgid:somemsgid@example.com is:unread". |
| [Query](../../aspose.email.clients.google/criteria/query/) { get; set; } | Возвращать только сообщения, соответствующие указанному запросу.Поддерживает тот же формат запросов, что и поле поиска Gmail. Например, "from:someuser@example.com rfc822msgid:somemsgid@example.com is:unread". |
| [Size](../../aspose.email.clients.google/criteria/size/) { get; set; } | Размер всего сообщения RFC822 в байтах, включая все заголовки и вложения. |
| [SizeComparison](../../aspose.email.clients.google/criteria/sizecomparison/) { get; set; } | Как размер сообщения в байтах должен соотноситься с полем размера. |
| [Subject](../../aspose.email.clients.google/criteria/subject/) { get; set; } | Регистронезависимая фраза, найденная в теме сообщения. Конечные и начальные пробелы удаляются, а соседние пробелы сворачиваются. |
| [To](../../aspose.email.clients.google/criteria/to/) { get; set; } | Отображаемое имя получателя или адрес электронной почты. Включает получателей в полях заголовков "to", "cc" и "bcc". Можно использовать просто локальную часть адреса электронной почты. Например, "example" и "example@" оба соответствуют "example@gmail.com". Это поле регистронезависимое. |

### См. также

* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


