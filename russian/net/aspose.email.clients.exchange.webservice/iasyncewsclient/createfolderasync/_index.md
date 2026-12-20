---
title: "IAsyncEwsClient.CreateFolderAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Создаёт новую папку"
type: docs
weight: 100
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createfolderasync/
---
## IAsyncEwsClient.CreateFolderAsync method

Создает новую папку

```csharp
public Task<ExchangeFolderInfo> CreateFolderAsync(string parentFolderUri, string name, 
    ExchangeFolderPermissionCollection permissions = null, string folderClass = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | String | URI родительской папки |
| name | String | Имя новой папки |
| разрешения | ExchangeFolderPermissionCollection | Разрешение на новую папку |
| folderClass | String | Класс новой папки |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Возвращает информацию о папке

### См. также

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeFolderPermissionCollection](../../../aspose.email.clients.exchange/exchangefolderpermissioncollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


