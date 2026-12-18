---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginGetMessageThreads 方法"
linktitle: "BeginGetMessageThreads"
articleTitle: "BeginGetMessageThreads"
second_title: "Aspose.Email for C++"
description: "开始异步获取邮件线程。"
type: docs
weight: 230
url: /zh/cpp/aspose.email.clients.imap/imapclient/begingetmessagethreads/
---

## BeginGetMessageThreads (1 of 2) {#begingetmessagethreads_1}

开始异步获取邮件线程。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMessageThreads(System::SharedPtr < BaseSearchConditions > conditions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 条件 | 线程条件。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginGetMessageThreads (2 of 2) {#begingetmessagethreads_2}

开始异步获取邮件线程。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginGetMessageThreads(System::SharedPtr < IConnection > connection, System::SharedPtr < BaseSearchConditions > conditions, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 条件 | 线程条件。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

