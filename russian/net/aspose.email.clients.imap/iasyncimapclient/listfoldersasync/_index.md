---
title: "IAsyncImapClient.ListFoldersAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncImapClient метод. Получает список подпапок в указанной папке"
type: docs
weight: 220
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/listfoldersasync/
---
## IAsyncImapClient.ListFoldersAsync method

Получает список подпапок в указанной папке

```csharp
public Task<ImapFolderInfoCollection> ListFoldersAsync(string parentFolder = null, 
    bool loadFullInfo = false, ListFoldersOptions options = ListFoldersOptions.None, 
    ListFoldersReturnOptions returnOptions = ListFoldersReturnOptions.None, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolder | String | Имя папки |
| loadFullInfo | Boolean | Если true, указывает, что информация о папке должна быть полностью получена с сервера, иначе получаются только имена папок. |
| options | ListFoldersOptions | Параметры операции |
| returnOptions | ListFoldersReturnOptions | Параметры возврата для операции |
| connection | IConnection | Подключение к серверу |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* enum [ListFoldersOptions](../../listfoldersoptions/)
* enum [ListFoldersReturnOptions](../../listfoldersreturnoptions/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


