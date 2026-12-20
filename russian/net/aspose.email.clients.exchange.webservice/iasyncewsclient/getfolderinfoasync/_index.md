---
title: "IAsyncEwsClient.GetFolderInfoAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Получает информацию о папке"
type: docs
weight: 340
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getfolderinfoasync/
---
## IAsyncEwsClient.GetFolderInfoAsync method

Получает информацию о папке

```csharp
public Task<ExchangeFolderInfo> GetFolderInfoAsync(string folder, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | URI папки, отличительное имя папки. path/to/folder также может быть использовано, если установлен UseSlashAsFolderSeparator |
| cancellationToken | CancellationToken | Токен отмены |

### Возвращаемое значение

[`ExchangeFolderInfo`](../../../aspose.email.clients.exchange/exchangefolderinfo/) который представляет информацию о папке

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folder* равно `null` или `empty` |
| [ExchangeException](../../../aspose.email/exchangeexception/) | Сервер вернул сообщение об ошибке |

### См. также

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


