---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListSubFolders 方法"
linktitle: "ListSubFolders"
articleTitle: "ListSubFolders"
second_title: "Aspose.Email for C++"
description: "从父文件夹获取子公共文件夹集合"
type: docs
weight: 1050
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/listsubfolders/
---

## ListSubFolders (1 of 3) {#listsubfolders_1}

从父文件夹获取子公共文件夹集合

**Returns:** ExchangeFolderInfoCollection that contains subfolders from the parent folder

```cpp
ListSubFolders(System::SharedPtr < ExchangeFolderInfo > parentFolder)
```

| 参数 | 描述 |
| --- | --- |
| parentFolder | 父 ExchangeFolderInfo |

---

## ListSubFolders (2 of 3) {#listsubfolders_2}

获取父级的子文件夹集合。

**Returns:** ExchangeFolderInfoCollection that contains subfolders from the parent folder

```cpp
ListSubFolders(System::String mailbox, System::String parentFolderUri)
```

| 参数 | 描述 |
| --- | --- |
| 邮箱 | 用于初始化文件夹 ID 类的邮箱。 |
| parentFolderUri | 父文件夹 |

---

## ListSubFolders (3 of 3) {#listsubfolders_3}

获取父级的子文件夹集合。

**Returns:** ExchangeFolderInfoCollection that contains subfolders from the parent folder

```cpp
ListSubFolders(System::String parentFolderUri)
```

| 参数 | 描述 |
| --- | --- |
| parentFolderUri | 父文件夹的 URI |

