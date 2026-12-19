---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::FolderExists метод"
linktitle: "FolderExists"
articleTitle: "FolderExists"
second_title: "Aspose.Email for C++"
description: "Проверяет, существует ли указанная папка."
type: docs
weight: 520
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/folderexists/
---

## FolderExists (1 of 2) {#folderexists_1}

Проверяет, существует ли указанная папка.

**Returns:** true if the specified folder exists in the specified parent folder; otherwise, false .

```cpp
FolderExists(System::String parentFolderUri, System::String folderName)
```

| Параметр | Описание |
| --- | --- |
| parentFolderUri | URI родительской папки. |
| folderName | Имя папки. |

---

## FolderExists (2 of 2) {#folderexists_2}

Проверяет, существует ли указанная папка.

**Returns:** true if the specified folder exists in the specified parent folder; otherwise, false .

```cpp
FolderExists(System::String parentFolderUri, System::String folderName, System::SharedPtr < ExchangeFolderInfo > & folder)
```

| Параметр | Описание |
| --- | --- |
| parentFolderUri | URI родительской папки. |
| folderName | Имя папки. |
| папка | Объект ExchangeFolderInfo, представляющий найденную информацию о папке, если папка существует. |

