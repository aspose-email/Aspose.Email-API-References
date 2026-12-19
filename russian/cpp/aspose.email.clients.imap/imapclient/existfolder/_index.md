---
title: "Aspose::Email::Clients::Imap::ImapClient::ExistFolder метод"
linktitle: "ExistFolder"
articleTitle: "ExistFolder"
second_title: "Aspose.Email for C++"
description: "Проверьте, существует ли эта папка"
type: docs
weight: 1100
url: /ru/cpp/aspose.email.clients.imap/imapclient/existfolder/
---

## ExistFolder (1 of 4) {#existfolder_1}

Проверьте, существует ли эта папка

**Returns:** Returns true if the folder is existing, otherwise returns false

```cpp
ExistFolder(System::SharedPtr < IConnection > connection, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Имя папки |

---

## ExistFolder (2 of 4) {#existfolder_2}

Проверьте, существует ли эта папка, и извлеките информацию о папке, если она существует

**Returns:** Returns true if the folder is existing, otherwise returns false

```cpp
ExistFolder(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < ImapFolderInfo > & folderInfo)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| folderName | Имя папки |
| folderInfo | Информация о папке |

---

## ExistFolder (3 of 4) {#existfolder_3}

Проверьте, существует ли эта папка

**Returns:** Returns true if the folder is existing, otherwise returns false

```cpp
ExistFolder(System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| folderName | Имя папки |

---

## ExistFolder (4 of 4) {#existfolder_4}

Проверьте, существует ли эта папка, и извлеките информацию о папке, если она существует

**Returns:** Returns true if the folder is existing, otherwise returns false

```cpp
ExistFolder(System::String folderName, System::SharedPtr < ImapFolderInfo > & folderInfo)
```

| Параметр | Описание |
| --- | --- |
| folderName | Имя папки |
| folderInfo | Информация о папке |

