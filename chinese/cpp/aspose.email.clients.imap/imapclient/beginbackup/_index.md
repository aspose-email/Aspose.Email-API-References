---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginBackup 方法"
linktitle: "BeginBackup"
articleTitle: "BeginBackup"
second_title: "Aspose.Email for C++"
description: "开始备份指定文件夹的内容"
type: docs
weight: 80
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginbackup/
---

## BeginBackup (1 of 12) {#beginbackup_1}

开始备份指定文件夹的内容

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 文件夹 | 要备份的文件夹 |
| stream | 要写入的流 |
| 选项 | 备份选项 |

---

## BeginBackup (2 of 12) {#beginbackup_2}

开始备份指定文件夹的内容

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 文件夹 | 要备份的文件夹 |
| stream | 要写入的流 |
| 选项 | 备份选项 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginBackup (3 of 12) {#beginbackup_3}

开始备份指定文件夹的内容

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 文件夹 | 要备份的文件夹 |
| stream | 要写入的流 |
| 选项 | 备份选项 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginBackup (4 of 12) {#beginbackup_4}

开始备份指定文件夹的内容

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 文件夹 | 要备份的文件夹 |
| fileName | 个人存储文件的路径 |
| 选项 | 备份选项 |

---

## BeginBackup (5 of 12) {#beginbackup_5}

开始备份指定文件夹的内容

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 文件夹 | 要备份的文件夹 |
| fileName | 个人存储文件的路径 |
| 选项 | 备份选项 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginBackup (6 of 12) {#beginbackup_6}

开始备份指定文件夹的内容

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < IConnection > connection, System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 文件夹 | 要备份的文件夹 |
| fileName | 个人存储文件的路径 |
| 选项 | 备份选项 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginBackup (7 of 12) {#beginbackup_7}

开始备份指定文件夹的内容

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 要备份的文件夹 |
| stream | 要写入的流 |
| 选项 | 备份选项 |

---

## BeginBackup (8 of 12) {#beginbackup_8}

开始备份指定文件夹的内容

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 要备份的文件夹 |
| stream | 要写入的流 |
| 选项 | 备份选项 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginBackup (9 of 12) {#beginbackup_9}

开始备份指定文件夹的内容

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < ImapFolderInfoCollection > folders, System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 要备份的文件夹 |
| stream | 要写入的流 |
| 选项 | 备份选项 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginBackup (10 of 12) {#beginbackup_10}

开始备份指定文件夹的内容

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 要备份的文件夹 |
| fileName | 个人存储文件的路径 |
| 选项 | 备份选项 |

---

## BeginBackup (11 of 12) {#beginbackup_11}

开始备份指定文件夹的内容

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 要备份的文件夹 |
| fileName | 个人存储文件的路径 |
| 选项 | 备份选项 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginBackup (12 of 12) {#beginbackup_12}

开始备份指定文件夹的内容

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginBackup(System::SharedPtr < ImapFolderInfoCollection > folders, System::String fileName, System::SharedPtr < BackupSettings > options, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 文件夹 | 要备份的文件夹 |
| fileName | 个人存储文件的路径 |
| 选项 | 备份选项 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

