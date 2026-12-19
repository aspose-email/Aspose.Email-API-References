---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::Backup метод"
linktitle: "Резервное копирование"
articleTitle: "Резервное копирование"
second_title: "Aspose.Email for C++"
description: "Создаёт резервные копии содержимого указанных папок"
type: docs
weight: 60
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/backup/
---

## Backup (1 of 2) {#backup_1}

Создаёт резервные копии содержимого указанных папок

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
Backup(System::SharedPtr < ExchangeFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, Storage::Pst::BackupOptions options)
```

| Параметр | Описание |
| --- | --- |
| папки | Папки для резервного копирования |
| поток | Поток для записи |
| options | Параметры резервного копирования |

---

## Backup (2 of 2) {#backup_2}

Создаёт резервные копии содержимого указанных папок

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
Backup(System::SharedPtr < ExchangeFolderInfoCollection > folders, System::String fileName, Storage::Pst::BackupOptions options)
```

| Параметр | Описание |
| --- | --- |
| папки | Папки для резервного копирования |
| fileName | Путь к персональному файлу хранилища |
| options | Параметры резервного копирования |

