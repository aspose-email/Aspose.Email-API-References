---
title: "IEWSClient.CreateItems"
second_title: "Aspose.Email для .NET справка по API"
description: "IEWSClient метод. Создаёт указанные элементы в указанном каталоге"
type: docs
weight: 530
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/createitems/
---
## IEWSClient.CreateItems method

Создает указанные элементы в указанной папке

```csharp
public ExchangeUploadItemResult[] CreateItems(ExchangeStreamedItem[] items, string parentFolderUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| items | ExchangeStreamedItem[] | Элементы для загрузки |
| parentFolderUri | String | Указывает папку, в которой размещать элементы |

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


