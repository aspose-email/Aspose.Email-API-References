---
title: "Перечисление SortingKey"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Imap.SortingKey enum. Критерии сортировки для команды SORT. Подробнее https//tools.ietf.org/html/rfc5256"
type: docs
weight: 15530
url: /ru/net/aspose.email.clients.imap/sortingkey/
---
## SortingKey enumeration

Критерии сортировки для команды «SORT». Подробнее: https://tools.ietf.org/html/rfc5256

```csharp
[Flags]
public enum SortingKey
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Arrival | `1` | По внутренней дате и времени сообщения. Это отличается от критерия ON в SEARCH, который использует только внутреннюю дату. |
| Cc | `2` | По первому адресу "cc". |
| Date | `4` | По дате и времени отправки. |
| From | `8` | По первому адресу "From". |
| Size | `10` | По размеру сообщения в октетах. |
| Subject | `20` | По теме |
| To | `40` | По первому адресу "To". |

### См. также

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


