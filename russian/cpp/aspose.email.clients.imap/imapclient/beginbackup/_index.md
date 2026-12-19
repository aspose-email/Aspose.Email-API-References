---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginBackup метод"
linktitle: "BeginBackup"
articleTitle: "BeginBackup"
second_title: "Aspose.Email for C++"
description: "Начинает создавать резервные копии содержимого указанных папок"
type: docs
weight: 80
url: /ru/cpp/aspose.email.clients.imap/imapclient/beginbackup/
---

## BeginBackup (1 of 12) {#beginbackup_1}

Начинает создавать резервные копии содержимого указанных папок

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| папки | Папки для резервного копирования |
| поток | Поток для записи |
| options | Параметры резервного копирования |

---

## BeginBackup (2 of 12) {#beginbackup_2}

Начинает создавать резервные копии содержимого указанных папок

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| папки | Папки для резервного копирования |
| поток | Поток для записи |
| options | Параметры резервного копирования |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginBackup (3 of 12) {#beginbackup_3}

Начинает создавать резервные копии содержимого указанных папок

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| папки | Папки для резервного копирования |
| поток | Поток для записи |
| options | Параметры резервного копирования |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginBackup (4 of 12) {#beginbackup_4}

Начинает создавать резервные копии содержимого указанных папок

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| папки | Папки для резервного копирования |
| fileName | Путь к персональному файлу хранилища |
| options | Параметры резервного копирования |

---

## BeginBackup (5 of 12) {#beginbackup_5}

Начинает создавать резервные копии содержимого указанных папок

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| папки | Папки для резервного копирования |
| fileName | Путь к персональному файлу хранилища |
| options | Параметры резервного копирования |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginBackup (6 of 12) {#beginbackup_6}

Начинает создавать резервные копии содержимого указанных папок

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| папки | Папки для резервного копирования |
| fileName | Путь к персональному файлу хранилища |
| options | Параметры резервного копирования |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginBackup (7 of 12) {#beginbackup_7}

Начинает создавать резервные копии содержимого указанных папок

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options)
```

| Параметр | Описание |
| --- | --- |
| папки | Папки для резервного копирования |
| поток | Поток для записи |
| options | Параметры резервного копирования |

---

## BeginBackup (8 of 12) {#beginbackup_8}

Начинает создавать резервные копии содержимого указанных папок

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| папки | Папки для резервного копирования |
| поток | Поток для записи |
| options | Параметры резервного копирования |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginBackup (9 of 12) {#beginbackup_9}

Начинает создавать резервные копии содержимого указанных папок

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| папки | Папки для резервного копирования |
| поток | Поток для записи |
| options | Параметры резервного копирования |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

---

## BeginBackup (10 of 12) {#beginbackup_10}

Начинает создавать резервные копии содержимого указанных папок

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options)
```

| Параметр | Описание |
| --- | --- |
| папки | Папки для резервного копирования |
| fileName | Путь к персональному файлу хранилища |
| options | Параметры резервного копирования |

---

## BeginBackup (11 of 12) {#beginbackup_11}

Начинает создавать резервные копии содержимого указанных папок

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback)
```

| Параметр | Описание |
| --- | --- |
| папки | Папки для резервного копирования |
| fileName | Путь к персональному файлу хранилища |
| options | Параметры резервного копирования |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |

---

## BeginBackup (12 of 12) {#beginbackup_12}

Начинает создавать резервные копии содержимого указанных папок

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| Параметр | Описание |
| --- | --- |
| папки | Папки для резервного копирования |
| fileName | Путь к персональному файлу хранилища |
| options | Параметры резервного копирования |
| обратный вызов | Ссылается на метод, который будет вызван при завершении соответствующей асинхронной операции. |
| состояние | Состояние. |

