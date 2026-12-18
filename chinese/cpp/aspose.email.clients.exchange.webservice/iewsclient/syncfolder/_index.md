---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::SyncFolder 方法"
linktitle: "SyncFolder"
articleTitle: "SyncFolder"
second_title: "Aspose.Email for C++"
description: "检索指定文件夹中项目的更改。"
type: docs
weight: 1490
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/syncfolder/
---

## SyncFolder (1 of 5) {#syncfolder_1}

检索指定文件夹中项目的更改。

**Returns:** Returns result of SyncFolder operation.

```cpp
SyncFolder(System::SharedPtr < SyncState > syncState)
```

| 参数 | 描述 |
| --- | --- |
| syncState | 同步状态。 |

---

## SyncFolder (2 of 5) {#syncfolder_2}

检索指定文件夹中项目和子文件夹的更改。

**Returns:** Returns result of SyncFolder operation.

```cpp
SyncFolder(System::String folderUri)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 文件夹 uri |

---

## SyncFolder (3 of 5) {#syncfolder_3}

检索指定文件夹中项目和子文件夹的更改。

**Returns:** Returns result of SyncFolder operation.

```cpp
SyncFolder(System::String folderUri, SyncFolderType syncType)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 文件夹 uri |
| syncType | 文件夹同步类型 |

---

## SyncFolder (4 of 5) {#syncfolder_4}

检索指定文件夹中项目的更改。

**Returns:** Returns result of SyncFolder operation.

```cpp
SyncFolder(System::String folderUri, System::String syncState)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 文件夹 uri |
| syncState | 可选的同步状态。首次同步时必须为 null。 |

---

## SyncFolder (5 of 5) {#syncfolder_5}

检索指定文件夹中项目的更改。

**Returns:** Returns result of SyncFolder operation.

```cpp
SyncFolder(System::String folderUri, System::String syncState, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> ignoreList)
```

| 参数 | 描述 |
| --- | --- |
| folderUri | 文件夹 uri |
| syncState | 可选的同步状态。首次同步时必须为 null。 |
| ignoreList | 应忽略的项目 URI 的可选列表。 |

