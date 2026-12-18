---
title: "Aspose::Email::Clients::Imap::ImapClient::ExistFolder 方法"
linktitle: "ExistFolder"
articleTitle: "ExistFolder"
second_title: "Aspose.Email for C++"
description: "检查此文件夹是否存在"
type: docs
weight: 1100
url: /zh/cpp/aspose.email.clients.imap/imapclient/existfolder/
---

## ExistFolder (1 of 4) {#existfolder_1}

检查此文件夹是否存在

**Returns:** Returns true if the folder is existing, otherwise returns false

```cpp
ExistFolder(System::SharedPtr < IConnection > connection, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 文件夹的名称 |

---

## ExistFolder (2 of 4) {#existfolder_2}

检查此文件夹是否存在，如果存在则提取文件夹信息

**Returns:** Returns true if the folder is existing, otherwise returns false

```cpp
ExistFolder(System::SharedPtr < IConnection > connection, System::String folderName, System::SharedPtr < ImapFolderInfo > & folderInfo)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| folderName | 文件夹的名称 |
| folderInfo | 文件夹信息 |

---

## ExistFolder (3 of 4) {#existfolder_3}

检查此文件夹是否存在

**Returns:** Returns true if the folder is existing, otherwise returns false

```cpp
ExistFolder(System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 文件夹的名称 |

---

## ExistFolder (4 of 4) {#existfolder_4}

检查此文件夹是否存在，如果存在则提取文件夹信息

**Returns:** Returns true if the folder is existing, otherwise returns false

```cpp
ExistFolder(System::String folderName, System::SharedPtr < ImapFolderInfo > & folderInfo)
```

| 参数 | 描述 |
| --- | --- |
| folderName | 文件夹的名称 |
| folderInfo | 文件夹信息 |

