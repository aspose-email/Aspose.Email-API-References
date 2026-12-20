---
title: "IEWSClient.UpdateItems"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Обновляет указанные элементы в почтовый ящик"
type: docs
weight: 1490
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/updateitems/
---
## IEWSClient.UpdateItems method

Обновляет указанные элементы в почтовом ящике

```csharp
public ExchangeUploadItemResult[] UpdateItems(ExchangeStreamedItem[] items, string parentFolderUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| items | ExchangeStreamedItem[] | Элементы для обновления |
| parentFolderUri | String | Указывает папку, содержащую элементы для обновления |

### Возвращаемое значение

Массив [`ExchangeUploadItemResult`](../../exchangeuploaditemresult/)

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *items* равно `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *items* равно `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* равно `null` или `empty` |

### См. также

* class [ExchangeUploadItemResult](../../exchangeuploaditemresult/)
* class [ExchangeStreamedItem](../../exchangestreameditem/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


