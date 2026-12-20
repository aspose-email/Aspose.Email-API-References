---
title: "Класс ExchangeFolderPageInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Exchange.ExchangeFolderPageInfo класс. Содержит информацию о полученной странице при использовании методов постраничного вывода"
type: docs
weight: 1880
url: /ru/net/aspose.email.clients.exchange/exchangefolderpageinfo/
---
## ExchangeFolderPageInfo class

Содержит информацию о полученной странице, когда используются методы постраничного вывода.

```csharp
public class ExchangeFolderPageInfo : PageInfo
```

## Свойства

| Имя | Описание |
| --- | --- |
| [AbsoluteOffset](../../aspose.email.clients/pageinfo/absoluteoffset/) { get; set; } | Получает дополнительное смещение, добавляемое к начальному индексу страницы. |
| [Items](../../aspose.email.clients.exchange/exchangefolderpageinfo/items/) { get; } | Получает коллекцию объектов ExchangeMessageInfo |
| [ItemsPerPage](../../aspose.email.clients/pageinfo/itemsperpage/) { get; set; } | Количество элементов на странице. |
| [LastPage](../../aspose.email.clients/pageinfo/lastpage/) { get; set; } | Указывает, является ли текущая страница последней страницей в представлении. |
| override [NextPage](../../aspose.email.clients.exchange/exchangefolderpageinfo/nextpage/) { get; } | Информация о следующей странице или null, если текущая страница последняя. |
| [PageOffset](../../aspose.email.clients/pageinfo/pageoffset/) { get; set; } | Получает смещение страницы |
| [TotalCount](../../aspose.email.clients/pageinfo/totalcount/) { get; set; } | Получает общее количество элементов в представлении |

### См. также

* class [PageInfo](../../aspose.email.clients/pageinfo/)
* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


