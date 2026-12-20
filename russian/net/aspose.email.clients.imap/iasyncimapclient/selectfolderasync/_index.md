---
title: "IAsyncImapClient.SelectFolderAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Выбирает указанную папку"
type: docs
weight: 340
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/selectfolderasync/
---
## IAsyncImapClient.SelectFolderAsync method

Выбирает указанную папку

```csharp
public Task SelectFolderAsync(string folderName, bool? readOnly = false, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| folderName | Nullable`1 | Папка для выбора |
| readOnly | IConnection | Указывает, следует ли выбирать папку только для чтения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


