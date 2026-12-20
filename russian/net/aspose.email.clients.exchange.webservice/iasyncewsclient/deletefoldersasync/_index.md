---
title: "IAsyncEwsClient.DeleteFoldersAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncEwsClient method. Удаляет папки"
type: docs
weight: 170
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/deletefoldersasync/
---
## IAsyncEwsClient.DeleteFoldersAsync method

Удаляет папки

```csharp
public Task DeleteFoldersAsync(IEnumerable<string> folderUris, bool deletePermanently = false, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUris | IEnumerable`1 | Список URI папок |
| deletePermanently | Boolean | Указывает, следует ли удалять папку навсегда или переместить её в папку DeletedItems |
| cancellationToken | CancellationToken | Токен отмены. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folderUris* равно `null` |

### См. также

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


