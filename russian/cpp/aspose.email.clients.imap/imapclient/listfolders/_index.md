---
title: "Aspose::Email::Clients::Imap::ImapClient::ListFolders метод"
linktitle: "ListFolders"
articleTitle: "ListFolders"
second_title: "Aspose.Email for C++"
description: "Получает список папок в почтовом ящике"
type: docs
weight: 1570
url: /ru/cpp/aspose.email.clients.imap/imapclient/listfolders/
---

## ListFolders (1 of 10) {#listfolders_1}

Получает список папок в почтовом ящике

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders()
```

---

## ListFolders (2 of 10) {#listfolders_2}

Получает список папок в почтовом ящике

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(bool loadFullInfo)
```

| Параметр | Описание |
| --- | --- |
| loadFullInfo | Если true, указывает, что информация о папке должна быть полностью получена с сервера, иначе извлекаются только имена папок. |

---

## ListFolders (3 of 10) {#listfolders_3}

Получает список папок в почтовом ящике

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::SharedPtr < IConnection > connection)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |

---

## ListFolders (4 of 10) {#listfolders_4}

Получает список папок в почтовом ящике

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::SharedPtr < IConnection > connection, bool loadFullInfo)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| loadFullInfo | Если true, указывает, что информация о папке должна быть полностью получена с сервера, иначе извлекаются только имена папок. |

---

## ListFolders (5 of 10) {#listfolders_5}

Получает список подпапок в указанной папке

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::SharedPtr < IConnection > connection, System::String parentFolder)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| parentFolder | Имя папки |

---

## ListFolders (6 of 10) {#listfolders_6}

Получает список подпапок в указанной папке

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::SharedPtr < IConnection > connection, System::String parentFolder, bool loadFullInfo)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| parentFolder | Имя папки |
| loadFullInfo | Если true, указывает, что информация о папке должна быть полностью получена с сервера, иначе извлекаются только имена папок. |

---

## ListFolders (7 of 10) {#listfolders_7}

Получает список подпапок в указанной папке

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::SharedPtr < IConnection > connection, System::String parentFolder, bool loadFullInfo, ListFoldersOptions options, ListFoldersReturnOptions returnOptions)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| parentFolder | Имя папки |
| loadFullInfo | Если true, указывает, что информация о папке должна быть полностью получена с сервера, иначе извлекаются только имена папок. |
| options | Параметры операции |
| returnOptions | Возврат параметров операции |

---

## ListFolders (8 of 10) {#listfolders_8}

Получает список подпапок в указанной папке

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::String parentFolder)
```

| Параметр | Описание |
| --- | --- |
| parentFolder | Имя папки |

---

## ListFolders (9 of 10) {#listfolders_9}

Получает список подпапок в указанной папке

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::String parentFolder, bool loadFullInfo)
```

| Параметр | Описание |
| --- | --- |
| parentFolder | Имя папки |
| loadFullInfo | Если true, указывает, что информация о папке должна быть полностью получена с сервера, иначе извлекаются только имена папок. |

---

## ListFolders (10 of 10) {#listfolders_10}

Получает список подпапок в указанной папке

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::String parentFolder, bool loadFullInfo, ListFoldersOptions options, ListFoldersReturnOptions returnOptions)
```

| Параметр | Описание |
| --- | --- |
| parentFolder | Имя папки |
| loadFullInfo | Если true, указывает, что информация о папке должна быть полностью получена с сервера, иначе извлекаются только имена папок. |
| options | Параметры операции |
| returnOptions | Возврат параметров операции |

