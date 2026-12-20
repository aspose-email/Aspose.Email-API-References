---
title: "IAsyncImapClient.UnsubscribeFolderAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Отправляет команду UNSUBSCRIBE, которая удаляет указанное имя почтового ящика из набора активных почтовых ящиков сервера."
type: docs
weight: 420
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/unsubscribefolderasync/
---
## IAsyncImapClient.UnsubscribeFolderAsync method

Отправил команду UNSUBSCRIBE, которая удаляет указанное имя почтового ящика из набора "активных" почтовых ящиков сервера.

```csharp
public Task UnsubscribeFolderAsync(string folderName, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| folderName | IConnection | Имя папки |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


