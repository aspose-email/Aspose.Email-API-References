---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::DeleteFolders 方法"
linktitle: "DeleteFolders"
articleTitle: "DeleteFolders"
second_title: "Aspose.Email for C++"
description: "删除指定的文件夹"
type: docs
weight: 270
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/deletefolders/
---

## DeleteFolders (1 of 4) {#deletefolders_1}

删除指定的文件夹

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
DeleteFolders(System::SharedPtr < ExchangeFolderInfoCollection > folders)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 一个 ExchangeFolderInfoCollection 包含有关要删除的文件夹的信息 |

---

## DeleteFolders (2 of 4) {#deletefolders_2}

删除指定的文件夹

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
DeleteFolders(System::SharedPtr < ExchangeFolderInfoCollection > folders, bool deletePermanently)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 一个 ExchangeFolderInfoCollection 包含有关要删除的文件夹的信息 |
| deletePermanently | 指示文件夹是应永久删除还是应移动到 DeletedItems 文件夹 |

---

## DeleteFolders (3 of 4) {#deletefolders_3}

删除指定的文件夹

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
DeleteFolders(System::SharedPtr < System::Collections::Specialized::StringCollection > folderUris)
```

| 参数 | 描述 |
| --- | --- |
| folderUris | 文件夹 URI |

---

## DeleteFolders (4 of 4) {#deletefolders_4}

删除文件夹

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
DeleteFolders(System::SharedPtr < System::Collections::Specialized::StringCollection > folderUris, bool deletePermanently)
```

| 参数 | 描述 |
| --- | --- |
| folderUris | 文件夹 Uri |
| deletePermanently | 指示文件夹是应永久删除还是应移动到 DeletedItems 文件夹 |

