---
title: "IAsyncEwsClient.CopyItemAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Копирует элемент в указанный каталог"
type: docs
weight: 80
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/copyitemasync/
---
## IAsyncEwsClient.CopyItemAsync method

Копирует элемент в указанную папку

```csharp
public Task<string> CopyItemAsync(string itemUri, string destinationFolderUri, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemUri | String | URI элемента |
| destinationFolderUri | String | URI папки назначения |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

URI скопированного сообщения

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *itemUri* равно `null` или `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderUri* равно `null` или `empty` |

### См. также

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


