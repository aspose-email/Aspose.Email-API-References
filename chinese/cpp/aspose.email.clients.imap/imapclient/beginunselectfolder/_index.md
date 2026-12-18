---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginUnselectFolder 方法"
linktitle: "BeginUnselectFolder"
articleTitle: "BeginUnselectFolder"
second_title: "Aspose.Email for C++"
description: "异步开始永久删除当前选定文件夹中标记为已删除的所有消息，并删除该文件夹的已选状态。"
type: docs
weight: 490
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginunselectfolder/
---

## BeginUnselectFolder (1 of 12) {#beginunselectfolder_1}

异步开始永久删除当前选定文件夹中标记为已删除的所有消息，并删除该文件夹的已选状态。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder()
```

---

## BeginUnselectFolder (2 of 12) {#beginunselectfolder_2}

异步取消选择当前已选择的文件夹。如果 doNotExpunge 属性为 true，则所有标记为已删除的邮件将被移除，否则删除操作被取消。请注意，此操作仅在服务器支持 RFC3691 时有效。查看更多 https://tools.ietf.org/html/rfc3691

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(bool doNotExpunge)
```

| 参数 | 描述 |
| --- | --- |
| doNotExpunge | 指定是否应移除标记为已删除的邮件。 |

---

## BeginUnselectFolder (3 of 12) {#beginunselectfolder_3}

异步取消选择当前已选择的文件夹。如果 doNotExpunge 属性为 true，则所有标记为已删除的邮件将被移除，否则删除操作被取消。请注意，此操作仅在服务器支持 RFC3691 时有效。查看更多 https://tools.ietf.org/html/rfc3691

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(bool doNotExpunge, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| doNotExpunge | 指定是否应移除标记为已删除的邮件。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginUnselectFolder (4 of 12) {#beginunselectfolder_4}

异步取消选择当前已选择的文件夹。如果 doNotExpunge 属性为 true，则所有标记为已删除的邮件将被移除，否则删除操作被取消。请注意，此操作仅在服务器支持 RFC3691 时有效。查看更多 https://tools.ietf.org/html/rfc3691

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(bool doNotExpunge, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| doNotExpunge | 指定是否应移除标记为已删除的邮件。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginUnselectFolder (5 of 12) {#beginunselectfolder_5}

异步开始永久删除当前选定文件夹中标记为已删除的所有消息，并删除该文件夹的已选状态。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginUnselectFolder (6 of 12) {#beginunselectfolder_6}

异步开始永久删除当前选定文件夹中标记为已删除的所有消息，并删除该文件夹的已选状态。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginUnselectFolder (7 of 12) {#beginunselectfolder_7}

异步开始永久删除当前选定文件夹中标记为已删除的所有消息，并删除该文件夹的已选状态。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::SharedPtr < IConnection > connection)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |

---

## BeginUnselectFolder (8 of 12) {#beginunselectfolder_8}

异步取消选择当前已选择的文件夹。如果 doNotExpunge 属性为 true，则所有标记为已删除的邮件将被移除，否则删除操作被取消。请注意，此操作仅在服务器支持 RFC3691 时有效。查看更多 https://tools.ietf.org/html/rfc3691

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::SharedPtr < IConnection > connection, bool doNotExpunge)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| doNotExpunge | 指定是否应移除标记为已删除的邮件。 |

---

## BeginUnselectFolder (9 of 12) {#beginunselectfolder_9}

异步取消选择当前已选择的文件夹。如果 doNotExpunge 属性为 true，则所有标记为已删除的邮件将被移除，否则删除操作被取消。请注意，此操作仅在服务器支持 RFC3691 时有效。查看更多 https://tools.ietf.org/html/rfc3691

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::SharedPtr < IConnection > connection, bool doNotExpunge, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| doNotExpunge | 指定是否应移除标记为已删除的邮件。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginUnselectFolder (10 of 12) {#beginunselectfolder_10}

异步取消选择当前已选择的文件夹。如果 doNotExpunge 属性为 true，则所有标记为已删除的邮件将被移除，否则删除操作被取消。请注意，此操作仅在服务器支持 RFC3691 时有效。查看更多 https://tools.ietf.org/html/rfc3691

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::SharedPtr < IConnection > connection, bool doNotExpunge, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| doNotExpunge | 指定是否应移除标记为已删除的邮件。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginUnselectFolder (11 of 12) {#beginunselectfolder_11}

异步开始永久删除当前选定文件夹中标记为已删除的所有消息，并删除该文件夹的已选状态。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::SharedPtr < IConnection > connection, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginUnselectFolder (12 of 12) {#beginunselectfolder_12}

异步开始永久删除当前选定文件夹中标记为已删除的所有消息，并删除该文件夹的已选状态。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginUnselectFolder(System::SharedPtr < IConnection > connection, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

