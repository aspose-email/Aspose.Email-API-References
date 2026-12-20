---
title: "IEWSClient.ExportItems"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Экспортирует указанные элементы из почтового ящика"
type: docs
weight: 700
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/exportitems/
---
## IEWSClient.ExportItems method

Экспортирует указанные элементы из почтового ящика

```csharp
public ExchangeStreamedItem[] ExportItems(params string[] itemIds)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemIds | String[] | Идентификаторы элементов для экспорта |

### Возвращаемое значение

Массив [`ExchangeStreamedItem`](../../exchangestreameditem/)

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *itemIds* равно `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *itemIds* равно `empty` |

### См. также

* class [ExchangeStreamedItem](../../exchangestreameditem/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


