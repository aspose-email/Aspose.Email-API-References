---
title: "Aspose::Email::Clients::Imap::ImapClient::Backup метод"
linktitle: "Резервное копирование"
articleTitle: "Резервное копирование"
second_title: "Aspose.Email for C++"
description: "Создаёт резервные копии содержимого указанных папок"
type: docs
weight: 40
url: /ru/cpp/aspose.email.clients.imap/imapclient/backup/
---

## Backup (1 of 4) {#backup_1}

Создаёт резервные копии содержимого указанных папок

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
Backup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| папки | Папки для резервного копирования |
| поток | Поток для записи |
| options | Параметры резервного копирования |

---

## Backup (2 of 4) {#backup_2}

Создаёт резервные копии содержимого указанных папок

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
Backup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| папки | Папки для резервного копирования |
| fileName | Путь к персональному файлу хранилища |
| options | Параметры резервного копирования |

---

## Backup (3 of 4) {#backup_3}

Создаёт резервные копии содержимого указанных папок

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
Backup(System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options)
```

| Параметр | Описание |
| --- | --- |
| папки | Папки для резервного копирования |
| поток | Поток для записи |
| options | Параметры резервного копирования |

---

## Backup (4 of 4) {#backup_4}

Создаёт резервные копии содержимого указанных папок

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
Backup(System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options)
```

| Параметр | Описание |
| --- | --- |
| папки | Папки для резервного копирования |
| fileName | Путь к персональному файлу хранилища |
| options | Параметры резервного копирования |

