---
title: "Aspose::Email::Clients::Imap::ImapClient::ListFolders 方法"
linktitle: "ListFolders"
articleTitle: "ListFolders"
second_title: "Aspose.Email for C++"
description: "获取邮箱中的文件夹列表"
type: docs
weight: 1570
url: /zh/cpp/aspose.email.clients.imap/imapclient/listfolders/
---

## ListFolders (1 of 10) {#listfolders_1}

获取邮箱中的文件夹列表

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders()
```

---

## ListFolders (2 of 10) {#listfolders_2}

获取邮箱中的文件夹列表

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(bool loadFullInfo)
```

| 参数 | 描述 |
| --- | --- |
| loadFullInfo | 如果为 true，则表示应完整地从服务器检索文件夹信息；否则仅检索文件夹名称。 |

---

## ListFolders (3 of 10) {#listfolders_3}

获取邮箱中的文件夹列表

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::SharedPtr < IConnection > connection)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |

---

## ListFolders (4 of 10) {#listfolders_4}

获取邮箱中的文件夹列表

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::SharedPtr < IConnection > connection, bool loadFullInfo)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| loadFullInfo | 如果为 true，则表示应完整地从服务器检索文件夹信息；否则仅检索文件夹名称。 |

---

## ListFolders (5 of 10) {#listfolders_5}

获取指定文件夹中的子文件夹列表

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::SharedPtr < IConnection > connection, System::String parentFolder)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| parentFolder | 文件夹的名称 |

---

## ListFolders (6 of 10) {#listfolders_6}

获取指定文件夹中的子文件夹列表

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::SharedPtr < IConnection > connection, System::String parentFolder, bool loadFullInfo)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| parentFolder | 文件夹的名称 |
| loadFullInfo | 如果为 true，则表示应完整地从服务器检索文件夹信息；否则仅检索文件夹名称。 |

---

## ListFolders (7 of 10) {#listfolders_7}

获取指定文件夹中的子文件夹列表

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::SharedPtr < IConnection > connection, System::String parentFolder, bool loadFullInfo, ListFoldersOptions options, ListFoldersReturnOptions returnOptions)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| parentFolder | 文件夹的名称 |
| loadFullInfo | 如果为 true，则表示应完整地从服务器检索文件夹信息；否则仅检索文件夹名称。 |
| 选项 | 操作的选项 |
| returnOptions | 返回操作的选项 |

---

## ListFolders (8 of 10) {#listfolders_8}

获取指定文件夹中的子文件夹列表

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::String parentFolder)
```

| 参数 | 描述 |
| --- | --- |
| parentFolder | 文件夹的名称 |

---

## ListFolders (9 of 10) {#listfolders_9}

获取指定文件夹中的子文件夹列表

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::String parentFolder, bool loadFullInfo)
```

| 参数 | 描述 |
| --- | --- |
| parentFolder | 文件夹的名称 |
| loadFullInfo | 如果为 true，则表示应完整地从服务器检索文件夹信息；否则仅检索文件夹名称。 |

---

## ListFolders (10 of 10) {#listfolders_10}

获取指定文件夹中的子文件夹列表

**Returns:** Collection of ImapFolderInfo objects

```cpp
ListFolders(System::String parentFolder, bool loadFullInfo, ListFoldersOptions options, ListFoldersReturnOptions returnOptions)
```

| 参数 | 描述 |
| --- | --- |
| parentFolder | 文件夹的名称 |
| loadFullInfo | 如果为 true，则表示应完整地从服务器检索文件夹信息；否则仅检索文件夹名称。 |
| 选项 | 操作的选项 |
| returnOptions | 返回操作的选项 |

