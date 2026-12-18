---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginCopyMessage 方法"
linktitle: "BeginCopyMessage"
articleTitle: "BeginCopyMessage"
second_title: "Aspose.Email for C++"
description: "开始异步复制。"
type: docs
weight: 120
url: /zh/cpp/aspose.email.clients.imap/imapclient/begincopymessage/
---

## BeginCopyMessage (1 of 12) {#begincopymessage_1}

开始异步复制。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessage(int32_t sequenceNumber, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| folderName | 文件夹的名称。 |

---

## BeginCopyMessage (2 of 12) {#begincopymessage_2}

开始异步复制。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessage(int32_t sequenceNumber, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| folderName | 文件夹的名称。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessage (3 of 12) {#begincopymessage_3}

开始异步复制。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessage(int32_t sequenceNumber, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| folderName | 文件夹的名称。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCopyMessage (4 of 12) {#begincopymessage_4}

开始异步复制。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| folderName | 文件夹的名称。 |

---

## BeginCopyMessage (5 of 12) {#begincopymessage_5}

开始异步复制。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| folderName | 文件夹的名称。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessage (6 of 12) {#begincopymessage_6}

开始异步复制。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| folderName | 文件夹的名称。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCopyMessage (7 of 12) {#begincopymessage_7}

开始异步复制。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| folderName | 文件夹的名称。 |

---

## BeginCopyMessage (8 of 12) {#begincopymessage_8}

开始异步复制。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| folderName | 文件夹的名称。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessage (9 of 12) {#begincopymessage_9}

开始异步复制。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| folderName | 文件夹的名称。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginCopyMessage (10 of 12) {#begincopymessage_10}

开始异步复制。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessage(System::String uniqueId, System::String folderName)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| folderName | 文件夹的名称。 |

---

## BeginCopyMessage (11 of 12) {#begincopymessage_11}

开始异步复制。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessage(System::String uniqueId, System::String folderName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| folderName | 文件夹的名称。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginCopyMessage (12 of 12) {#begincopymessage_12}

开始异步复制。

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginCopyMessage(System::String uniqueId, System::String folderName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| folderName | 文件夹的名称。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

