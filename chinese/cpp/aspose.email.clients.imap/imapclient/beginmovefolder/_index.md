---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginMoveFolder 方法"
linktitle: "BeginMoveFolder"
articleTitle: "BeginMoveFolder"
second_title: "Aspose.Email for C++"
description: "异步将指定文件夹及其子文件夹移动到新位置。"
type: docs
weight: 350
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginmovefolder/
---

## BeginMoveFolder (1 of 6) {#beginmovefolder_1}

异步将指定文件夹及其子文件夹移动到新位置。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveFolder(System::SharedPtr < IConnection > connection, System::String newParentFolder, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| newParentFolder | 移动后文件夹的新位置 |
| folderName | 要移动的文件夹 |

---

## BeginMoveFolder (2 of 6) {#beginmovefolder_2}

异步将指定文件夹及其子文件夹移动到新位置。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveFolder(System::SharedPtr < IConnection > connection, System::String newParentFolder, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| newParentFolder | 移动后文件夹的新位置 |
| folderName | 要移动的文件夹 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveFolder (3 of 6) {#beginmovefolder_3}

异步将指定文件夹及其子文件夹移动到新位置。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveFolder(System::SharedPtr < IConnection > connection, System::String newParentFolder, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| newParentFolder | 移动后文件夹的新位置 |
| folderName | 要移动的文件夹 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginMoveFolder (4 of 6) {#beginmovefolder_4}

异步将指定文件夹及其子文件夹移动到新位置。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveFolder(System::String newParentFolder, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| newParentFolder | 移动后文件夹的新位置 |
| folderName | 要移动的文件夹 |

---

## BeginMoveFolder (5 of 6) {#beginmovefolder_5}

异步将指定文件夹及其子文件夹移动到新位置。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveFolder(System::String newParentFolder, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| newParentFolder | 移动后文件夹的新位置 |
| folderName | 要移动的文件夹 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginMoveFolder (6 of 6) {#beginmovefolder_6}

异步将指定文件夹及其子文件夹移动到新位置。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginMoveFolder(System::String newParentFolder, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| newParentFolder | 移动后文件夹的新位置 |
| folderName | 要移动的文件夹 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

