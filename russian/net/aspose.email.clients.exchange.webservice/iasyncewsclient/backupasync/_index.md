---
title: "IAsyncEwsClient.BackupAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncEwsClient method. Создаёт резервные копии содержимого указанных папок"
type: docs
weight: 50
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/backupasync/
---
## BackupAsync(ExchangeFolderInfoCollection, string, BackupOptions, CancellationToken) {#backupasync_1}

Создаёт резервные копии содержимого указанных папок.

```csharp
public Task BackupAsync(ExchangeFolderInfoCollection folders, string fileName, 
    BackupOptions options, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папки | ExchangeFolderInfoCollection | Коллекция папок для резервного копирования. |
| fileName | String | Путь к файлу личного хранилища. |
| options | BackupOptions | Параметры резервного копирования. |
| cancellationToken | CancellationToken | Токен отмены. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | Значение *fileName* равно `null` или `empty`. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* равен `null`. |

### См. также

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [BackupOptions](../../../aspose.email.storage.pst/backupoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)

---

## BackupAsync(ExchangeFolderInfoCollection, Stream, BackupOptions, CancellationToken) {#backupasync}

Создаёт резервные копии содержимого указанных папок.

```csharp
public Task BackupAsync(ExchangeFolderInfoCollection folders, Stream stream, BackupOptions options, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папки | ExchangeFolderInfoCollection | Коллекция папок для резервного копирования. |
| поток | Stream | Поток для записи. |
| options | BackupOptions | Параметры резервного копирования. |
| cancellationToken | CancellationToken | Токен отмены. |

### Исключения

| исключение | условие |
| --- | --- |
| NotSupportedException | Указанный поток не поддерживает запись. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* или *stream* равно `null`. |

### См. также

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [BackupOptions](../../../aspose.email.storage.pst/backupoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


