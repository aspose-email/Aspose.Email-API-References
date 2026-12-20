---
title: "IAsyncEwsClient.ListSubFoldersAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Получает коллекцию дочерних папок из родительской"
type: docs
weight: 480
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listsubfoldersasync/
---
## IAsyncEwsClient.ListSubFoldersAsync method

Получает коллекцию дочерних папок от родительской

```csharp
public Task<ExchangeFolderInfoCollection> ListSubFoldersAsync(string mailbox, 
    string parentFolderUri, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| почтовый ящик | String | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| parentFolderUri | String | Родительская папка |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

[`ExchangeFolderInfoCollection`](../../../aspose.email.clients.exchange/exchangefolderinfocollection/) that contains subfolders from the parent folder

### См. также

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


