---
title: "IAsyncEwsClient.FolderExistsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Проверяет, существует ли указанная папка"
type: docs
weight: 310
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/folderexistsasync/
---
## IAsyncEwsClient.FolderExistsAsync method

Проверяет, существует ли указанная папка.

```csharp
public Task<bool> FolderExistsAsync(string parentFolderUri, string folderName, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | String | URI родительской папки. |
| folderName | String | Имя папки. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

`true`, если указанный каталог существует в указанном родительском каталоге; в противном случае `false`.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* или *folderName* равны `null` или `empty` |

### См. также

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


