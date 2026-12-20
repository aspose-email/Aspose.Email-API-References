---
title: "IAsyncEwsClient.EmptyFolderAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncEwsClient method. Очищает указанную папку"
type: docs
weight: 200
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/emptyfolderasync/
---
## IAsyncEwsClient.EmptyFolderAsync method

Очищает указанную папку

```csharp
public Task EmptyFolderAsync(string folderUri, 
    EmptyFolderOptions options = EmptyFolderOptions.None, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | Указывает каталог, который необходимо очистить |
| options | EmptyFolderOptions | Указывает параметры очистки каталога |
| cancellationToken | CancellationToken | Токен отмены. |

### Исключения

| исключение | условие |
| --- | --- |
| [ExchangeException](../../../aspose.email/exchangeexception/) | Операция EmptyFolder завершилась неудачей |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderUri* равно `null` или `empty` |

### См. также

* enum [EmptyFolderOptions](../../emptyfolderoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


