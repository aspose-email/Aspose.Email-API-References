---
title: "IAsyncImapClient.BackupAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncImapClient метод. Создаёт резервные копии содержимого указанных папок"
type: docs
weight: 40
url: /ru/net/aspose.email.clients.imap/iasyncimapclient/backupasync/
---
## BackupAsync(ImapFolderInfoCollection, Stream, BackupSettings, IConnection, CancellationToken) {#backupasync}

Создаёт резервные копии содержимого указанных папок

```csharp
public Task BackupAsync(ImapFolderInfoCollection folders, Stream stream, BackupSettings options, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | ImapFolderInfoCollection | Подключение к серверу |
| папки | Stream | Папки для резервного копирования |
| поток | BackupSettings | Поток для записи |
| options | IConnection | Параметры резервного копирования |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* class [BackupSettings](../../backupsettings/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)

---

## BackupAsync(ImapFolderInfoCollection, string, BackupSettings, IConnection, CancellationToken) {#backupasync_1}

Создаёт резервные копии содержимого указанных папок

```csharp
public Task BackupAsync(ImapFolderInfoCollection folders, string fileName, BackupSettings options, 
    IConnection connection = null, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | ImapFolderInfoCollection | Подключение к серверу |
| папки | String | Папки для резервного копирования |
| fileName | BackupSettings | Путь к файлу персонального хранилища |
| options | IConnection | Параметры резервного копирования |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapFolderInfoCollection](../../imapfolderinfocollection/)
* class [BackupSettings](../../backupsettings/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


