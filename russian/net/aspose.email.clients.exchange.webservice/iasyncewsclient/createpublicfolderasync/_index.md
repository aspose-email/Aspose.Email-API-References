---
title: "IAsyncEwsClient.CreatePublicFolderAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Создает указанный публичный каталог в корневом публичном каталоге"
type: docs
weight: 130
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createpublicfolderasync/
---
## CreatePublicFolderAsync(string, ExchangeFolderPermissionCollection, ExchangeFolderType, string, CancellationToken) {#createpublicfolderasync}

Создает указанную общедоступную папку в корневой общедоступной папке

```csharp
public Task<ExchangeFolderInfo> CreatePublicFolderAsync(string name, 
    ExchangeFolderPermissionCollection permissions, ExchangeFolderType folderType, 
    string parentFolderUri = null, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя новой папки |
| разрешения | ExchangeFolderPermissionCollection | Разрешение на новую папку |
| folderType | ExchangeFolderType | Тип папки |
| parentFolderUri | String | URI родительской папки |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Возвращает информацию о папке

### См. также

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeFolderPermissionCollection](../../../aspose.email.clients.exchange/exchangefolderpermissioncollection/)
* enum [ExchangeFolderType](../../../aspose.email.clients.exchange/exchangefoldertype/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)

---

## CreatePublicFolderAsync(string, ExchangeFolderPermissionCollection, string, CancellationToken) {#createpublicfolderasync_1}

Создает указанную общедоступную папку в корневой общедоступной папке

```csharp
public Task<ExchangeFolderInfo> CreatePublicFolderAsync(string name, 
    ExchangeFolderPermissionCollection permissions, string parentFolderUri = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя новой папки |
| разрешения | ExchangeFolderPermissionCollection | Разрешение на новую папку |
| parentFolderUri | String | URI родительской папки |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Возвращает информацию о папке

### См. также

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeFolderPermissionCollection](../../../aspose.email.clients.exchange/exchangefolderpermissioncollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


