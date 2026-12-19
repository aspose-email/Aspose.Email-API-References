---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListSubFolders метод"
linktitle: "ListSubFolders"
articleTitle: "ListSubFolders"
second_title: "Aspose.Email for C++"
description: "Получает коллекцию дочерних публичных папок из родительской."
type: docs
weight: 1050
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/listsubfolders/
---

## ListSubFolders (1 of 3) {#listsubfolders_1}

Получает коллекцию дочерних публичных папок из родительской.

**Returns:** ExchangeFolderInfoCollection that contains subfolders from the parent folder

```cpp
ListSubFolders(System::SharedPtr < ExchangeFolderInfo > parentFolder)
```

| Параметр | Описание |
| --- | --- |
| parentFolder | Родительский ExchangeFolderInfo |

---

## ListSubFolders (2 of 3) {#listsubfolders_2}

Получает коллекцию дочерних папок из родителя

**Returns:** ExchangeFolderInfoCollection that contains subfolders from the parent folder

```cpp
ListSubFolders(System::String mailbox, System::String parentFolderUri)
```

| Параметр | Описание |
| --- | --- |
| почтовый ящик | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| parentFolderUri | Родительская папка |

---

## ListSubFolders (3 of 3) {#listsubfolders_3}

Получает коллекцию дочерних папок из родителя

**Returns:** ExchangeFolderInfoCollection that contains subfolders from the parent folder

```cpp
ListSubFolders(System::String parentFolderUri)
```

| Параметр | Описание |
| --- | --- |
| parentFolderUri | URI родительской папки |

