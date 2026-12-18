---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginSortMessageThreads 方法"
linktitle: "BeginSortMessageThreads"
articleTitle: "BeginSortMessageThreads"
second_title: "Aspose.Email for C++"
description: "异步开始对消息线程进行排序。"
type: docs
weight: 460
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginsortmessagethreads/
---

## BeginSortMessageThreads (1 of 2) {#beginsortmessagethreads_1}

异步开始对消息线程进行排序。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSortMessageThreads(System::SharedPtr < IConnection > connection, System::SharedPtr < SortConditions > conditions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 条件 | 排序条件。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSortMessageThreads (2 of 2) {#beginsortmessagethreads_2}

异步开始对消息线程进行排序。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSortMessageThreads(System::SharedPtr < SortConditions > conditions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 条件 | 排序条件。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

