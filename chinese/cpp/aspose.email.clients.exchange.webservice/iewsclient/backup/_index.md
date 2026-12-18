---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::Backup method"
linktitle: "Backup"
articleTitle: "Backup"
second_title: "Aspose.Email for C++"
description: "备份指定文件夹的内容"
type: docs
weight: 60
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/backup/
---

## Backup (1 of 2) {#backup_1}

备份指定文件夹的内容

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
Backup(System::SharedPtr < ExchangeFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, Storage::Pst::BackupOptions options)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 要备份的文件夹 |
| stream | 要写入的流 |
| 选项 | 备份选项 |

---

## Backup (2 of 2) {#backup_2}

备份指定文件夹的内容

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
Backup(System::SharedPtr < ExchangeFolderInfoCollection > folders, System::String fileName, Storage::Pst::BackupOptions options)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 要备份的文件夹 |
| fileName | 个人存储文件的路径 |
| 选项 | 备份选项 |

