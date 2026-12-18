---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginFetchAttachment 方法"
linktitle: "BeginFetchAttachment"
articleTitle: "BeginFetchAttachment"
second_title: "Aspose.Email for C++"
description: "开始获取附件。"
type: docs
weight: 190
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginfetchattachment/
---

## BeginFetchAttachment (1 of 6) {#beginfetchattachment_1}

开始获取附件。

**Returns:** Fetched attachment.

```cpp
BeginFetchAttachment(int32_t sequenceNumber, System::String attachmentName)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| attachmentName | 附件名称 |

---

## BeginFetchAttachment (2 of 6) {#beginfetchattachment_2}

开始获取附件。

**Returns:** Fetched attachment.

```cpp
BeginFetchAttachment(int32_t sequenceNumber, System::String attachmentName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| attachmentName | 附件名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginFetchAttachment (3 of 6) {#beginfetchattachment_3}

开始获取附件。

**Returns:** Fetched attachment.

```cpp
BeginFetchAttachment(int32_t sequenceNumber, System::String attachmentName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| attachmentName | 附件名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginFetchAttachment (4 of 6) {#beginfetchattachment_4}

开始获取附件。

**Returns:** Fetched attachment.

```cpp
BeginFetchAttachment(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String attachmentName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| attachmentName | 附件名称 |

---

## BeginFetchAttachment (5 of 6) {#beginfetchattachment_5}

开始获取附件。

**Returns:** Fetched attachment.

```cpp
BeginFetchAttachment(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String attachmentName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| attachmentName | 附件名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginFetchAttachment (6 of 6) {#beginfetchattachment_6}

开始获取附件。

**Returns:** Fetched attachment.

```cpp
BeginFetchAttachment(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String attachmentName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| attachmentName | 附件名称 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

