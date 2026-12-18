---
title: "Aspose::Email::Clients::Pop3::Pop3Client::BeginSaveMessage 方法"
linktitle: "BeginSaveMessage"
articleTitle: "BeginSaveMessage"
second_title: "Aspose.Email for C++"
description: "异步开始 SaveMessage 操作"
type: docs
weight: 160
url: /zh/cpp/aspose.email.clients.pop3/pop3client/beginsavemessage/
---

## BeginSaveMessage (1 of 12) {#beginsavemessage_1}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| outputStream | 用于保存消息的流 |

---

## BeginSaveMessage (2 of 12) {#beginsavemessage_2}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| outputStream | 用于保存消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSaveMessage (3 of 12) {#beginsavemessage_3}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| outputStream | 用于保存消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSaveMessage (4 of 12) {#beginsavemessage_4}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| outputStream | 用于保存消息的流 |

---

## BeginSaveMessage (5 of 12) {#beginsavemessage_5}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| outputStream | 用于保存消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSaveMessage (6 of 12) {#beginsavemessage_6}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| outputStream | 用于保存消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSaveMessage (7 of 12) {#beginsavemessage_7}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| outputStream | 用于保存消息的流 |

---

## BeginSaveMessage (8 of 12) {#beginsavemessage_8}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| outputStream | 用于保存消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSaveMessage (9 of 12) {#beginsavemessage_9}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一 Id |
| outputStream | 用于保存消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSaveMessage (10 of 12) {#beginsavemessage_10}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| outputStream | 用于保存消息的流 |

---

## BeginSaveMessage (11 of 12) {#beginsavemessage_11}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| outputStream | 用于保存消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSaveMessage (12 of 12) {#beginsavemessage_12}

异步开始 SaveMessage 操作

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一 Id |
| outputStream | 用于保存消息的流 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

