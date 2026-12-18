---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::FolderExists 方法"
linktitle: "FolderExists"
articleTitle: "FolderExists"
second_title: "Aspose.Email for C++"
description: "检查指定的文件夹是否存在。"
type: docs
weight: 520
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/folderexists/
---

## FolderExists (1 of 2) {#folderexists_1}

检查指定的文件夹是否存在。

**Returns:** true if the specified folder exists in the specified parent folder; otherwise, false .

```cpp
FolderExists(System::String parentFolderUri, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| parentFolderUri | 父文件夹的 uri。 |
| folderName | 文件夹名称。 |

---

## FolderExists (2 of 2) {#folderexists_2}

检查指定的文件夹是否存在。

**Returns:** true if the specified folder exists in the specified parent folder; otherwise, false .

```cpp
FolderExists(System::String parentFolderUri, System::String folderName, System::SharedPtr < ExchangeFolderInfo > & folder)
```

| 参数 | 描述 |
| --- | --- |
| parentFolderUri | 父文件夹的 uri。 |
| folderName | 文件夹名称。 |
| 文件夹 | 如果文件夹存在，则返回表示找到的文件夹信息的 ExchangeFolderInfo。 |

