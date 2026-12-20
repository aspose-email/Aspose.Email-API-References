---
title: "IAsyncImapClient.GetFolderInfoAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncImapClient. Возвращает информацию о указанном каталоге без его выбора"
type: docs
weight: 160
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/getfolderinfoasync/
---
## IAsyncImapClient.GetFolderInfoAsync method

Возвращает информацию о указанной папке без её выбора

```csharp
public Task<ImapFolderInfo> GetFolderInfoAsync(string folderName, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| folderName | IConnection | Папка, информацию о которой необходимо получить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Информация о указанной папке

### См. также

* class [ImapFolderInfo](../../imapfolderinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


