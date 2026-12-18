---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginSaveMessage 方法"
linktitle: "BeginSaveMessage"
articleTitle: "BeginSaveMessage"
second_title: "Aspose.Email for C++"
description: "异步开始 SaveMessage 操作"
type: docs
weight: 430
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginsavemessage/
---

## BeginSaveMessage (1 of 24) {#beginsavemessage_1}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| resultStream | 用于接收消息的流 |

---

## BeginSaveMessage (2 of 24) {#beginsavemessage_2}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| resultStream | 用于接收消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSaveMessage (3 of 24) {#beginsavemessage_3}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| resultStream | 用于接收消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSaveMessage (4 of 24) {#beginsavemessage_4}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| fileName | 本地文件的路径。该路径不能是目录 |

---

## BeginSaveMessage (5 of 24) {#beginsavemessage_5}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::String fileName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| fileName | 本地文件的路径。该路径不能是目录 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSaveMessage (6 of 24) {#beginsavemessage_6}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::String fileName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| fileName | 本地文件的路径。该路径不能是目录 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSaveMessage (7 of 24) {#beginsavemessage_7}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| resultStream | 用于接收消息的流 |

---

## BeginSaveMessage (8 of 24) {#beginsavemessage_8}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| resultStream | 用于接收消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSaveMessage (9 of 24) {#beginsavemessage_9}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| resultStream | 用于接收消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSaveMessage (10 of 24) {#beginsavemessage_10}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| fileName | 本地文件的路径。该路径不能是目录 |

---

## BeginSaveMessage (11 of 24) {#beginsavemessage_11}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String fileName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| fileName | 本地文件的路径。该路径不能是目录 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSaveMessage (12 of 24) {#beginsavemessage_12}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String fileName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| fileName | 本地文件的路径。该路径不能是目录 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSaveMessage (13 of 24) {#beginsavemessage_13}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| resultStream | 用于接收消息的流 |

---

## BeginSaveMessage (14 of 24) {#beginsavemessage_14}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| resultStream | 用于接收消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSaveMessage (15 of 24) {#beginsavemessage_15}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| resultStream | 用于接收消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSaveMessage (16 of 24) {#beginsavemessage_16}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| fileName | 本地文件的路径。该路径不能是目录 |

---

## BeginSaveMessage (17 of 24) {#beginsavemessage_17}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String fileName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| fileName | 本地文件的路径。该路径不能是目录 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSaveMessage (18 of 24) {#beginsavemessage_18}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String fileName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| fileName | 本地文件的路径。该路径不能是目录 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSaveMessage (19 of 24) {#beginsavemessage_19}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| resultStream | 用于接收消息的流 |

---

## BeginSaveMessage (20 of 24) {#beginsavemessage_20}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| resultStream | 用于接收消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSaveMessage (21 of 24) {#beginsavemessage_21}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > resultStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| resultStream | 用于接收消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSaveMessage (22 of 24) {#beginsavemessage_22}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| fileName | 本地文件的路径。该路径不能是目录 |

---

## BeginSaveMessage (23 of 24) {#beginsavemessage_23}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::String fileName, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| fileName | 本地文件的路径。该路径不能是目录 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSaveMessage (24 of 24) {#beginsavemessage_24}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::String fileName, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| fileName | 本地文件的路径。该路径不能是目录 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

