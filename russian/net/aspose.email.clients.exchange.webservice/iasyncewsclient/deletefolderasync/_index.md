---
title: "IAsyncEwsClient.DeleteFolderAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Удаляет папку"
type: docs
weight: 160
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/deletefolderasync/
---
## IAsyncEwsClient.DeleteFolderAsync method

Удаляет папку

```csharp
public Task DeleteFolderAsync(string folderUri, bool deletePermanently = false, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | URI папки |
| deletePermanently | Boolean | Указывает, следует ли удалять папку навсегда или переместить её в папку DeletedItems |
| cancellationToken | CancellationToken | Токен отмены. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderUri* равно `null` или пустой |

### См. также

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


