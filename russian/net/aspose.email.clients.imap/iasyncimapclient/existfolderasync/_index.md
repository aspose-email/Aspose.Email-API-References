---
title: "IAsyncImapClient.ExistFolderAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Проверяет, существует ли эта папка"
type: docs
weight: 130
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/existfolderasync/
---
## IAsyncImapClient.ExistFolderAsync method

Проверьте, существует ли эта папка

```csharp
public Task<bool> ExistFolderAsync(string folderName, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| folderName | IConnection | Имя папки |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Возвращает true, если папка существует, иначе возвращает false

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


