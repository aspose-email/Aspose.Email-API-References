---
title: "ExchangeClient.Backup"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ExchangeClient. Создаёт резервные копии содержимого указанных папок"
type: docs
weight: 100
url: /ru/net/aspose.email.clients.exchange.dav/exchangeclient/backup/
---
## Backup(ExchangeFolderInfoCollection, string, BackupOptions) {#backup_1}

Создаёт резервные копии содержимого указанных папок

```csharp
public void Backup(ExchangeFolderInfoCollection folders, string fileName, BackupOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папки | ExchangeFolderInfoCollection | Папки для резервного копирования |
| fileName | String | Путь к файлу персонального хранилища |
| options | BackupOptions | Параметры резервного копирования |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | Значение *fileName* равно `null` или `empty` |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* равен `null` |

### См. также

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [BackupOptions](../../../aspose.email.storage.pst/backupoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## Backup(ExchangeFolderInfoCollection, Stream, BackupOptions) {#backup}

Создаёт резервные копии содержимого указанных папок

```csharp
public void Backup(ExchangeFolderInfoCollection folders, Stream stream, BackupOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папки | ExchangeFolderInfoCollection | Папки для резервного копирования |
| поток | Stream | Поток для записи |
| options | BackupOptions | Параметры резервного копирования |

### Исключения

| исключение | условие |
| --- | --- |
| NotSupportedException | Указанный поток не поддерживает запись |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* или *stream* равен `null` |

### См. также

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [BackupOptions](../../../aspose.email.storage.pst/backupoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


