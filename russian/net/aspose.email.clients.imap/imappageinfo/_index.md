---
title: "Класс ImapPageInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Imap.ImapPageInfo класс. Содержит информацию о полученной странице при использовании методов постраничного вывода"
type: docs
weight: 15260
url: /ru/net/aspose.email.clients.imap/imappageinfo/
---
## ImapPageInfo class

Содержит информацию о полученной странице, когда используются методы постраничного вывода.

```csharp
public class ImapPageInfo : PageInfo
```

## Свойства

| Имя | Описание |
| --- | --- |
| [AbsoluteOffset](../../aspose.email.clients/pageinfo/absoluteoffset/) { get; set; } | Получает дополнительное смещение, добавляемое к начальному индексу страницы. |
| [Items](../../aspose.email.clients.imap/imappageinfo/items/) { get; } | Возвращает коллекцию объектов ImapMessageInfo |
| [ItemsPerPage](../../aspose.email.clients/pageinfo/itemsperpage/) { get; set; } | Количество элементов на странице. |
| [LastPage](../../aspose.email.clients/pageinfo/lastpage/) { get; set; } | Указывает, является ли текущая страница последней страницей в представлении. |
| override [NextPage](../../aspose.email.clients.imap/imappageinfo/nextpage/) { get; } | Информация о следующей странице или null, если текущая страница последняя. |
| [PageOffset](../../aspose.email.clients/pageinfo/pageoffset/) { get; set; } | Получает смещение страницы |
| [TotalCount](../../aspose.email.clients/pageinfo/totalcount/) { get; set; } | Получает общее количество элементов в представлении |

### См. также

* class [PageInfo](../../aspose.email.clients/pageinfo/)
* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


