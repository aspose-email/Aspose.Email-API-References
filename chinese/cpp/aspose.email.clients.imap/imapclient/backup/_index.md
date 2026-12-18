---
title: "Aspose::Email::Clients::Imap::ImapClient::Backup method"
linktitle: "Backup"
articleTitle: "Backup"
second_title: "Aspose.Email for C++"
description: "备份指定文件夹的内容"
type: docs
weight: 40
url: /zh/cpp/aspose.email.clients.imap/imapclient/backup/
---

## Backup (1 of 4) {#backup_1}

备份指定文件夹的内容

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
Backup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 文件夹 | 要备份的文件夹 |
| stream | 要写入的流 |
| 选项 | 备份选项 |

---

## Backup (2 of 4) {#backup_2}

备份指定文件夹的内容

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
Backup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 文件夹 | 要备份的文件夹 |
| fileName | 个人存储文件的路径 |
| 选项 | 备份选项 |

---

## Backup (3 of 4) {#backup_3}

备份指定文件夹的内容

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
Backup(System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 要备份的文件夹 |
| stream | 要写入的流 |
| 选项 | 备份选项 |

---

## Backup (4 of 4) {#backup_4}

备份指定文件夹的内容

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
Backup(System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 要备份的文件夹 |
| fileName | 个人存储文件的路径 |
| 选项 | 备份选项 |

